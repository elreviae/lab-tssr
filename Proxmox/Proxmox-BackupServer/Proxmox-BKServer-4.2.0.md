# Configuration de Proxmox Backup Server v4.2.0

***Article source :*** *https://rdr-it.com/proxmox-sauvegarde-avec-proxmox-backup-server/*

## LAB - FORMATION TSSR 2026 : 

**@IP** : 172.16.20.250

- VLAN 20

- URL INTERFACE WEB : https://172.16.20.250:8007/

- User admin : root
- Mot de passe : “MonMotDePasse”

**Informations techniques du serveur :**

![Image: image_001](./Proxmox-BKServer-4.2.0_images/image_001.png)

**1- Création d’un nouveau directory « proxmox-bk » sur disque 4To « /dev/sdb »**

![Image: image_002](./Proxmox-BKServer-4.2.0_images/image_002.png)

**2- Le Datastore est ajouté automatiquement ensuite :**

![Image: image_003](./Proxmox-BKServer-4.2.0_images/image_003.png)

**3- Déclarer le serveur PSB dans Proxmox, que l’on pourra utiliser comme cible de sauvegarde ensuite :**

- Copier le fingerprint
![Image: image_004](./Proxmox-BKServer-4.2.0_images/image-fingerprint.png)

- Dans Proxmox VE : *Datacenter > Storage > Add > Proxmox Backup Server*
![Image: image_005](./Proxmox-BKServer-4.2.0_images/Image-Add-ProxmoxBackupServer.png)

- Remplir les champs:

![Image: image-champs-formulaire](./Proxmox-BKServer-4.2.0_images/image-champs-formulaire.png)

**4- Mise en place de la sauvegarde :**

- Aller sur Datacenter puis Backup. Créer un « Job de sauvegarde » cliquer sur Add.

![Image: image_007](./Proxmox-BKServer-4.2.0_images/image_004.png)

- Configurer la rétention souhaitée, garder 3 points de sauvegarde puis cliquer sur « Create » :

![Image: image_008](./Proxmox-BKServer-4.2.0_images/image_005.png)

![Image: image_009](./Proxmox-BKServer-4.2.0_images/image_006.png)

**5- Vérification des sauvegardes depuis Proxmox VE et Proxmox BS :**

![Image: image_010](./Proxmox-BKServer-4.2.0_images/image_007.png)

![Image: image_008](./Proxmox-BKServer-4.2.0_images/image_008.png)