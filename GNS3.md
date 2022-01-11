
# Pourquoi GNS3

GNS3 permet de virtualiser une topologie réseau composé d'une grande variété d'appareils réseaux et de systèmes d'exploitation. Ce logiciel sera utilisé dans le cours afin d'approfondir votre apprentissage sur l'analyse des protocoles réseaux, et solidifier votre compréhension de l'architecture d'un réseau TCP/IP, routage IP et Ethernet. 

Le GUI GNS3 est l'outil principal avec lequel vous allez construire les topologies réseau et interagir avec les différents éléments. 

![GNS GUI](img/GNS3-GUI.png)



# Requis pour l'installation

Les appareils réseaux et postes de travails sont virtualisés dans GNS3 

Une installation de GNS3 sous Windows et MacOS nécessite **trois** composantes logiciels:

1. GNS3 GUI: Le client GNS3 avec une interface graphique pour construire et gérer la simulation. Disponible en [téléchargement sur le site GNS3](https://www.gns3.com/software/download) (Gratuit, mais requiert la création d'un compte) 
2. VM GNS3: Le serveur GNS3 où sont exécutées les images de routeurs, PC et réseautique entre les appareils virtualisés. Cette VM utilise Ubuntu pré-configuré pour offrir tous les services nécessaires pour GNS3. Disponible en téléchargement sur le site GNS3. Lorsque décompressé, fichier téléchargé sera "GNS3 VM.ova"
3. VMware: Logiciel de virtualisation pour exécuter la VM GNS3. Dans notre cas nous utiliserons VMware Workstation player. Disponible en téléchargement sur le site de VMWare

**Si votre poste de travail est sous Linux**, il n'est pas nécessaire d'installer de VM GNS3 ou VMware. Les instructions sont disponibles sur le site GNS3: [GNS3 Linux install](https://docs.gns3.com/docs/getting-started/installation/linux/)

![Topologie de GNS3 sur une machine](img/topologie_gns3.png)



# Étapes d'installation (Windows, MacOS)

Les instructions d'installation plus détaillées sont disponible sur la page https://docs.gns3.com/docs/

1. Téléchargez les fichiers d'installation nécessaires, soit: [GNS3](https://www.gns3.com/software/download), [GNS3 VM pour VMware](https://www.gns3.com/software/download-vm) et [VMWare Workstation Player](https://www.vmware.com/ca/products/workstation-player.html).

> **IMPORTANT:** assurez-vous que la version téléchargée de `GNS` et `GNS VM` sont identiques

2. Installez VMware Workstation Player 16.

> **IMPORTANT:** assurez-vous d'avoir la version **16** de VMware

3. Dans VMWare, ouvrez le fichier de GNS3 VM en appuyant sur **CTRL+O** et sélectionnant le fichier **_.ova_**
4. Installez GNS3 en vous assurant d'inclure GNS3 VM dans la section **_choose components_** et VMware Workstation lorsque demandé.
> **IMPORTANT** Choisissez le répertoire par défaut proposé durant l'installation de VMware pour l'emplacement des images (pour contourner une [limitation présente dans la version gratuite de VMware](https://docs.gns3.com/docs/getting-started/setup-wizard-gns3-vm#import-gns3-vm-into-vmware-workstation))

<div style="width: 40%; height: 40%">

![](img/VMplayer-import.png)

</div>


# Configuration

## Configurer GNS3 pour utiliser VMware
GNS3 doit être configuré pour utiliser la VM sous VMware. Si cette configuration n'a pas été fait durant l'installation de GNS3, elle sera lancée via un **_setup wizard_** lors du premier lancement de GNS3.  Il est également possible d'effectuer cette configuration à partir de la fenêtre des préférences de GNS3 (**CTRL+SHIFT+P** (**CMD+SHIFT+P**) et naviguant vers GNS3 VM.):

1. Assurez-vous que GNS3 VM est coché.
2. Sélectionnez comme **_Virtualization Engine_** "_VMware Workstation/player_" (Windows) ou "VMware Fusion" (MacOS).
3. **_VM name_** doit représenter la VM de GNS3 que vous avez importé précédemment dans VMware avec le fichier **_.ova_** (ex: "GNS3 VM")

![](img/GNS3_VM_prefs.png)

## Importer des appareils
1. Dans le menu de gauche, cliquez sur **+New Template**. Assurez-vous de choisir l'option _Install an appliance from the GNS3 server (recommended)_ 

![](img/ajout_appareil_1.png)

2. Entrez dans la barre de recherche le nom de l'appareil à ajouter. Pour les projets du cours, deux appareils sont requis: **ipterm** et **FRR**. 
 - ipterm est un docker Linux utilisé comme poste dans les laboratoires
 - FRR utilise le logiciel open source [FRRouting](https://frrouting.org/) pour offrir les fonctions de routage dans le laboratoire 3.

![](img/ipterm.png)

3. Une image "qcow2" est requise pour l'installation de FRR. La page de téléchargement est lancée à partir de GNS3. Lorsque le téléchargement est terminé, l'installation se poursuivra dans GNS3.

![](img/FRR.png)

4. Vous devriez avoir les appareils disponibles dans le menu GNS3.

![](img/installation_terminee.png)

