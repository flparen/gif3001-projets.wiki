# Composantes de GNS3
Une installation de GNS3 sous Windows et MacOS nécessite **trois** composantes logiciels:

1. GNS3 GUI: Le client GNS3 avec une interface graphique pour construire et gérer la simulation. Disponible en téléchargement sur le site GNS3. (Gratuit, mais requiert la création d'un compte)
2. VM GNS3: Le serveur GNS3 où sont exécutées les images de routeurs, PC et réseautique entre les appareils virtualisés. Cette VM utilise Ubuntu 18, et est déjà configurée pour offrir tous les services nécessaires pour GNS3. Disponible en téléchargement sur le site GNS3. Lorsque décompressé, fichier téléchargé sera "GNS3 VM.ova"
3. VMware: Logiciel de virtualisation pour exécuter la VM GNS3. Dans notre cas nous utiliserons VMware Workstation player. Disponible en téléchargement sur le site de VMWare

![Topologie de GNS3 sur une machine](https://github.com/flparen/gif3001-projets/blob/master/topologie_gns3.png)


**Si votre poste de travail est sous Linux**, il n'est pas nécessaire d'installer de VM GNS3 ou VMware. Les instructions sont disponibles sur le site GNS3: [GNS3 Linux install](https://docs.gns3.com/docs/getting-started/installation/linux/)

# Installation

1. Téléchargez les fichiers d'installation nécessaires, soit: [GNS3](https://www.gns3.com/software/download), [GNS3 VM pour VMware](https://www.gns3.com/software/download-vm) et [VMWare Workstation Player](https://www.vmware.com/ca/products/workstation-player.html){:target="\_blank"}.

> **IMPORTANT:** assurez-vous que la version téléchargée de `GNS` et `GNS VM` sont identiques

2. Installez VMware Workstation Player 16.

> **IMPORTANT:** assurez-vous d'avoir la version **16** de VMware

3. Dans VMWare, ouvrez le fichier de GNS3 VM en appuyant sur **CTRL+O** et sélectionnant le fichier **_.ova_**
4. Installez GNS3 en vous assurant d'inclure GNS3 VM dans la section **_choose components_** et VMware Workstation lorsque demandé.
5. L'installation du toolbox de Solar-Winds est facultative.

# Configuration

## Configurer GNS3 pour utiliser VMware
Si vous ne l'avez pas fait durant l'installation de GNS3, vous pouvez aussi configurer GNS3 pour utiliser la GSN3-VM à partir du **_setup wizzard_** lors du premier lancement, ou encore dans les paramètres en appuyant sur **CTRL+SHIFT+P** (**CMD+SHIFT+P**) et naviguant vers GNS3 VM.

1. Assurez-vous que GNS3 VM est coché.
2. Sélectionnez comme **_Virtualization Engine_** "_VMware Workstation/player_" (Windows) ou "VMware Fusion" (MacOS).
3. **_VM name_** doit représenter la VM de GNS3 que vous avez importé précédemment dans VMware avec le fichier **_.ova_**

## Importer des appareils
1. Dans le menu de gauche, cliquez sur **+New Template**.

![](https://github.com/flparen/gif3001-projets/blob/master/ajout_appareil_1.png)

2. Entrez dans la barre de recherche le nom de l'appareil que vous désirez ajouter (**ipterm** pour le labo1 et **Cumulus** pour le labo3).

![](https://github.com/flparen/gif3001-projets/blob/master/ajout_appareil_2.png)

3. Téléchargez l'image .qcow2 de [CumulusLinux 3.7.10 ici](https://ln.sync.com/dl/4e32ce5c0/gz9hwtqa-vqdbtmem-ehgpperq-u3pmqrwh), sauvegardez-la dans le répertoire de votre choix et importez l'image à partir du dossier que vous l'avez téléchargé.

![](https://github.com/flparen/gif3001-projets/blob/master/ajout_appareil_cumulus.png)

4. Félicitations, vous pouvez maintenant utiliser votre nouvel appareil dans le menu du **#1**.
