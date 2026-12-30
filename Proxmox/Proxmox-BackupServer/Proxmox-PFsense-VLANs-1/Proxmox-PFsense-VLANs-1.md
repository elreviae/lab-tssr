# Installation PFSENSE sur Proxmox VE v9 et VLAN (virtuels)

## LAB - FORMATION TSSR 2026 : 

- **Réseau AFPA :** 10.120.28.x

- **Routage :** 192.168.10.x

**Vm-PfSense**

- **Interface WAN - VMBR0 :** 10.120.28.57 /24
- **Interface LAN - VMBR1 :** 192.168.10.0 /24
- **Interface LAN (stagiaire) - VMBR1\_1 :** 172.16.10.0 /24
- **VLANs :**
  - **vlanM10 :** 192.168.11.0/24 sur VMBR1 – VLAN TAG 10
  - **vlanM20 :** 192.168.12.0/24 sur VMBR1 – VLAN TAG 20

------------------------------------------------------------------------------

**pfSense Web GUI :**

- https://10.120.28.57/
- http://192.168.10.1/
- **Identifiants par défaut pfSense :** admin / pfsense
- **Hostname :** pfSense-max
- **Domain :** pfSense-max.home.lander

**Virtual Machine ID 107 (VM-Win10-Max):**

- vlanM10
- **@IP :** 192.168.10.201
- **GW :** 192.168.10.1

**VLAN (virtuels) avec pfSense et PROXMOX :**

**Création nouvelle carte réseau dans proxmox ->** *vmbr1\_1* : 172.16.10.0/24 (pour Rés. Management) **![Image: image_001](./Proxmox-PFsense-VLANs_images/image_001.png)**

**Application du nouveau** *vmbr1\_1* **dans interfaces PFsense -> OPT1 ->  vtnet2 :**

**![Image: image_002](./Proxmox-PFsense-VLANs_images/image_002.png)**

**Configuration en IPv4 statique OPT1 :**

![Image: image_003](./Proxmox-PFsense-VLANs_images/image_003.png)

**Création VLANs et Vlan Tags depuis Proxmox VE :**

**![Image: image_004](./Proxmox-PFsense-VLANs_images/image_004.png)**

**Application des VLANs PROXMOX depuis PFSense :**

**![Image: image_005](./Proxmox-PFsense-VLANs_images/image_005.png)**


**Application des VLANs PROXMOX depuis PFSense :**

**![Image: image_005](./Proxmox-PFsense-VLANs_images/image_006.png)**