---
title: "Proxmox Backup Server (PBS) : Découverte"
description: "Découvre Proxmox Backup Server, installe-le, prépare un datastore, crée un utilisateur administrateur et connecte le serveur de sauvegarde à ton hyperviseur Proxmox VE."
show_toc: true
---

## Introduction

Dans cette ressource, tu vas découvrir les bases de **Proxmox Backup Server (PBS)**, une solution de sauvegarde open-source utilisée pour la sauvegarde et la restauration de machines virtuelles, de conteneurs, et de serveurs physiques.

![](images/introduction-1.png)

## 🎯 Objectifs

- ✅ Déployer la solution Proxmox Backup Server
- ✅ Configurer certains éléments principaux de PBS
- ✅ Connecter Proxmox Backup Server à Proxmox VE

## 👉 Prérequis

Pour réaliser cette ressource, tu devras :
- Disposer d'un hyperviseur Proxmox VE opérationnel (Il peut être virtualisé dans une instance de ton hyperviseur de niveau 2 préféré (VirtualBox ou VMware Workstation))
- Avoir des connaissances de base sur Proxmox VE

Tu peux te référer aux ressources suivantes en ce qui concerne les connaissances basiques sur Proxmox VE :

[Voir la ressource "Proxmox : Installation"](https://simplonco.github.io/infra-proxmox-installation/)  
[Voir la ressource "Proxmox : Mise en place de VM"](https://simplonco.github.io/infra-proxmox-mise-en-place-de-vm/)

## 💽 Proxmox Backup Server

### Présentation

Proxmox Backup Server est une solution de sauvegarde qui permet de sauvegarder et restaurer tes machines virtuelles, tes conteneurs et même tes hyperviseurs Proxmox VE physiques.

Cet outil est basé sur Debian et écrit principalement en Rust pour garantir de bonnes performances. Il est proposé en version communautaire ou avec du support éditeur via des souscriptions.

### Fonctionnalités principales

Cette solution open source et gratuite (licence GNU AGPLv3) embarque les fonctionnalités suivantes :
- sauvegarde incrémentielle pour machines virtuelles, conteneurs et serveurs physiques
- intégration étroite avec Proxmox Virtual Environment (PVE)
- chiffrement (AES-256) et compression (Zstandard) à la source
- déduplication côté serveur (par VM et entre les VMs d'un même datastore)
- synchronisation sur d'autres serveurs distants (pour respecter la règle des 3.2.1)
- restauration au niveau fichier sans devoir restaurer toute la VM
- somme de contrôle pour vérifier l'intégrité des sauvegardes (SHA-256)
- architecture client-serveur avec les communications chiffrées en TLS
- interface Web d'administration
- support des [bitmaps sales QEMU](https://www.qemu.org/docs/master/interop/bitmaps.html) (ressemblant à VMware CBT)
- API RESTful
- contrôle d'accès basé sur des rôles (RBAC)
- OpenID, 2FA

### Fonctionnement

Dans PBS, les données sont découpées en blocs (chunks) identifiés par un condensat (SHA-256) dans un index. La déduplication est basée sur la réutilisation des blocs (plusieurs index peuvent pointer vers un même bloc pour réduire le stockage nécessaire).

À chaque nouvelle sauvegarde, le client télécharge la liste des blocs déjà présents sur le serveur et ne transfère que les blocs modifiés pour réduire la bande passante réseau et la fenêtre de sauvegarde.

Lien vers la documentation de Proxmox Backup Server :  
[https://pbs.proxmox.com/docs/](https://pbs.proxmox.com/docs/)
{:.alert-info}

## 🔨 Installation et configuration

Tu peux choisir d'installer PBS en machine virtuelle avec du stockage distant en NFS par exemple ou plus logiquement directement sur un serveur physique (bare metal).  
Il est évidemment préconisé de déployer Proxmox Backup Server dans un environnement bare metal plutôt qu'en machine virtuelle au sein de ton hyperviseur ou cluster d'hyperviseur Proxmox.  
En effet, c'est un peu étrange d'héberger une solution de sauvegarde dans l'environnement qu'il est censé pouvoir restaurer en cas de sinistre…

✨ Rends-toi sur le site officiel de la solution pour télécharger sa dernière version : [https://www.proxmox.com/en/proxmox-backup-server/get-started](https://www.proxmox.com/en/proxmox-backup-server/get-started)

✨ On ne va pas s'attarder sur l'installation qui est très simple. Crée une machine virtuelle dans ton hyperviseur VMware Workstation ou VirtualBox en utilisant l'image `.iso` téléchargée.

Pour les configurations minimales préconisées, tu peux lire cette page :  
[https://pbs.proxmox.com/docs/installation.html#minimum-server-requirements-for-evaluation](https://pbs.proxmox.com/docs/installation.html#minimum-server-requirements-for-evaluation)
{:.alert-info}

Assure-toi que dans ta configuration, la machine virtuelle Proxmox VE et la machine virtuelle PBS peuvent communiquer.
{:.alert-warning}

✨ Une fois l'installation terminée, le terminal affiche l’adresse de connexion à l’interface graphique (port 8007 par défaut) :

![](images/installation-et-configuration-1.png)

✨ Par défaut, le gestionnaire de paquets est configuré pour pointer vers la version `enterprise`. Pour passer sur la version communautaire, il faut modifier le fichier `pbs-enterprise.list` :

```bash
root@pbs:~# cat /etc/apt/sources.list.d/pbs-enterprise.list

#deb https://enterprise.proxmox.com/debian/pbs bookworm pbs-enterprise
# PBS pbs-no-subscription repository provided by proxmox.com,
# NOT recommended for production use
deb http://download.proxmox.com/debian/pbs bookworm pbs-no-subscription

root@pbs:~# apt update && apt upgrade
```

✨ Pour gagner un peu de ressources, si tu n'utilises pas le service NFS pour stocker tes sauvegardes, tu peux le supprimer :

```bash
root@pbs:~# apt purge rpcbind
```

✨ PBS repose principalement sur 2 services :

- le service `proxmox-backup-proxy` expose l'API PBS en HTTPS sur le port 8007 (tcp). Il tourne avec des permissions restreintes (utilisateur `backup`) et transmet les opérations qui nécessitent des permissions étendues au service `proxmox-backup`

- le service `proxmox-backup` expose l'API de gestion sur le port 82 uniquement en localhost

✨ Depuis le navigateur de ta machine hôte, connecte-toi à l'interface graphique de ton serveur PBS :

![](images/installation-et-configuration-2.png)

### Initialisation d'un disque de stockage

Un **datastore** est l'emplacement où sont stockées les sauvegardes. Un serveur PBS doit avoir au moins un **datastore** configuré.  
Il peut être constitué d'une grappe RAID formatée en XFS ou EXT4, un point de montage NFS ou encore un pool ZFS.

Dans notre architecture de découverte de PBS, nous allons faire simple : un simple disque secondaire formaté en `ext4`.

✨ Déploie un second disque (50 Go par exemple) sur ton serveur PBS

✨ Depuis l'interface graphique, clique sur **Stockage et disques** afin d'afficher le disque non encore monté. Sélectionne le disque à ajouter à PBS et clique sur **Initialiser le disque avec GPT** :

![](images/initialisation-d-un-disque-de-stockage-1.png)

✨ Maintenant que le second disque est initialisé, nous devons créer un répertoire pour le futur stockage de données :

- Clique sur **Stockage et disques** et sélectionne le disque
- Clique sur le bouton **Répertoire**
- Clique sur le bouton **Créer : Répertoire**
- Ton disque secondaire doit être affiché par défaut (`/dev/sdb`)

✨Dans cette fenêtre, tu vas renseigner les informations sur le système de fichier à utiliser (formatage). Tu as le choix entre un système de fichier `xfs` et `ext4`.

Il faut savoir que **xfs** ne dispose d'aucun utilitaire permettant de réduire la taille d'un système de fichiers. Tu ne peux qu'augmenter la taille d'un système de fichiers xfs. En comparaison, ext4 permet à la fois d'étendre et de réduire la taille d'un système de fichiers.

Choisis **ext4**, donne un nom à ton stockage et vérifie que la case **Ajouter en tant qu’entrepôt de données** est sélectionnée, puis clique sur le bouton **Créer** :

![](images/initialisation-d-un-disque-de-stockage-2.png)

✨ Ton répertoire de stockage est créé :

![](images/initialisation-d-un-disque-de-stockage-3.png)

### Création d'un utilisateur *Administrateur PBS*

Dans cette étape, nous allons créer un utilisateur dans le PBS dont le rôle sera d’être l’administrateur du serveur de stockage (on évitera ainsi de travailler avec le compte **root** en production).

✨ Dans le menu de gauche du PBS, clique sur **Configuration** et **Contrôle d’accès**

✨ Dans **Gestion des utilisateurs**, clique sur **Ajouter** :

![](images/creation-d-un-utilisateur-administrateur-1.png)

✨ Renseigne les champs **Nom d’utilisateur** et **Mot de passe**, puis clique sur **Ajouter** :

![](images/creation-d-un-utilisateur-administrateur-2.png)

✨ On va maintenant accorder les droits à cet utilisateur. Sélectionne **Autorisations** dans le bandeau supérieur, puis **Ajouter**, et enfin **Autorisations de l'utilisateur** :

![](images/creation-d-un-utilisateur-administrateur-3.png)

✨ Dans la fenêtre qui s'ouvre, renseigne les champs comme ceci :

![](images/creation-d-un-utilisateur-administrateur-4.png)

La permission **DatastorePowerUser** permet à l'utilisateur de gérer les sauvegardes.
{:.alert-info}

### Montage du datastore dans l'hyperviseur Proxmox

Le datastore étant créé sur PBS, il faut maintenant le déclarer, c’est-à-dire le monter, dans ton hyperviseur Proxmox.

Cependant, avant de déclarer ce datastore dans l'hyperviseur Proxmox, nous devons copier l’empreinte du serveur PBS afin de la coller par la suite lors de la déclaration de l’entrepôt.

✨ Dans PBS, clique sur **Tableau de bord**

✨ Clique, en haut à droite, sur **Afficher l’empreinte**

✨ L’empreinte s’affiche, copie-la dans le presse-papier :

![](images/montage-du-datastore-dans-l-hyperviseur-1.png)

✨ Connecte-toi à l’interface de ton hyperviseur Proxmox ou ton cluster Proxmox.

✨ Dans la vue serveur, clique sur le nom du nœud Proxmox.

✨ Dans le volet de droite, clique sur Stockage.

✨ Clique le bouton **Ajouter**. Clique sur **Proxmox Backup Server**.

![](images/montage-du-datastore-dans-l-hyperviseur-2.png)

✨ Dans la fenêtre, configure les différents champs selon tes propres paramètres :

* **ID** : nom que tu donnes à ton stockage du point de vue de l'hyperviseur
* **Serveur** : adresse IP ou FQDN du serveur PBS
* **Nom d'utilisateur** et **Mot de passe** : l'utilisateur créé précédemment
* **Noeud** : tes noeuds qui auront accès à ce stockage
* **Datastore** : le nom du datastore que tu as créé précédemment
* **Empreinte** : colle ici le fingerprint de ton serveur PBS

![](images/montage-du-datastore-dans-l-hyperviseur-3.png)

✨ Ton stockage de sauvegarde est maintenant visible et configuré :

![](images/montage-du-datastore-dans-l-hyperviseur-4.png)

Ton architecture est maintenant configurée et prête pour accueillir tes sauvegardes de machines virtuelles Proxmox VE.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est le rôle principal de Proxmox Backup Server (PBS) ?", "options": ["Surveiller les performances des hyperviseurs Proxmox VE", "Sauvegarder et restaurer des machines virtuelles, des conteneurs et des serveurs physiques", "Gérer les machines virtuelles dans Proxmox VE", "Déployer des environnements virtuels"], "correct": 1}, {"question": "Quelle est la principale différence entre les systèmes de fichiers XFS et EXT4 dans PBS ?", "options": ["XFS ne peut pas être réduit, contrairement à EXT4", "EXT4 ne peut pas être étendu, contrairement à XFS", "XFS est plus rapide que EXT4", "EXT4 supporte moins de données que XFS"], "correct": 0}, {"question": "Quelles fonctionnalités Proxmox Backup Server offre-t-il pour améliorer l'efficacité des sauvegardes ?", "options": ["Chiffrement DES", "Sauvegarde incrémentielle et déduplication", "Sauvegarde différentielle uniquement", "Aucune compression"], "correct": 1}, {"question": "Quel format de fichier est recommandé pour une banque de données simple sur PBS ?", "options": ["NTFS", "BTRFS", "EXT4", "FAT32"], "correct": 2}, {"question": "Quelle autorisation doit être accordée à un utilisateur pour lui permettre de gérer les sauvegardes sur un datastore dans PBS ?", "options": ["Administrateur du magasin de données", "Utilisateur du magasin de données", "Magasin de données PowerUser", "BackupViewer"], "correct": 2}, {"question": "Pourquoi est-il recommandé d'installer PBS sur un serveur physique (bare metal) plutôt que sur une machine virtuelle ?", "options": ["Meilleure compatibilité avec Proxmox VE", "Réduire l'usage de la bande passante", "Pour éviter de dépendre du même environnement qu'il doit sauvegarder", "Pour limiter les besoins en espace disque"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

Le challenge est simplement de mettre en place l'architecture comme indiqué dans la ressource.
