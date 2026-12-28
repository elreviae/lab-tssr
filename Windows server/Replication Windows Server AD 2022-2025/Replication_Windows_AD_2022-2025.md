# RÉPLICATION WINDOWS AD 2022 – 2025

## LAB PROXMOX VE - FORMATION TSSR 2026 :

**1- WINDOWS 2022 - SERVEUR**

**NOM SRV : srv-2022**

- IP vmbr1 : 192.168.10.251/24
- VLAN 10
- GW : 192.168.10.254 (pfSense)

**RÔLES :**

- AD DS
- Domaine : max-tssr.lan
- DNS
- DHCP

**![Image: image_001](./Replication_Windows_AD_2022-2025_images/image_001.png)**

**2-** **WINDOWS 2025 - SERVEUR (REPLICATION de SRV-2022)**

**NOM SRV : srv-2025**

- IP vmbr1 : 192.168.10.252/24
- VLAN 10
- GW : 192.168.10.254 (pfSense)

**RÔLES :**

- AD DS
- Domaine : max-tssr.lan
- DNS
- DHCP

![Image: image_002](./Replication_Windows_AD_2022-2025_images/image_002.png)

![Image: image_003](./Replication_Windows_AD_2022-2025_images/image_003.png)

**1-** Ajouter un second contrôleur de domaine (DC) sous **Windows Server 2025** dans un domaine existant sous **Windows Server 2022** pour la tolérance aux pannes de l’infrastructure.

**2-** **Étape préliminaire : configuration DNS :**

Pour que **srv-2025** puisse rejoindre le domaine ***max-tssr.lan***, il doit **impérativement** être capable de le résoudre. Actuellement, son DNS principal pointe sur lui-même (192.168.10.252), mais il ne connaît pas encore le domaine.

Modifier la configuration réseau de **srv-2025** comme ceci avant de commencer :

- **DNS Principal :** 192.168.10.251 (Il interroge le contrôleur de domaine existant)
- **DNS Secondaire :** 127.0.0.1 ou 1.1.1.1

**3-** **Installation du rôle AD DS sur Windows Server 2025 :**

Méthode rapide en PowerShell. En ligne de commande PowerShell (Exécuter en tant qu'administrateur) :
```text
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```
**4- Promotion en tant que Contrôleur de Domaine secondaire :**

Une fois le rôle installé, une notification (le petit drapeau jaune) apparaît dans le Gestionnaire de serveur.
Cliquer sur "Promouvoir ce serveur en contrôleur de domaine".

**1- Configuration du déploiement :** Sélectionner **"Ajouter un contrôleur de domaine à un domaine existant"**.

**2- Domaine :** Indiquer ***max-tssr.lan***

**3- Informations d'identification :** Cliquer sur "Modifier" et saisir le compte Administrateur du domaine
***max-tssr.lan*** (ex: max-tssr\Administrateur).

**4- Options du contrôleur de domaine :** \* Laisser cocher **DNS** et **Catalogue global (GC)**.

- Choisir le site (par défaut Default-First-Site-Name).
- Saisir un mot de passe fort pour le mode de restauration des services d'annuaire (DSRM).

**5- Options de réplication :** Dans "Répliquer depuis", on peut sélectionner spécifiquement ***srv-2022.max-tssr.lan*** ou laisser sur "N'importe quel contrôleur de domaine".

**6- Vérification des prérequis :** Windows Server 2025 va valider la compatibilité. Windows Server 2025 supporte parfaitement la coexistence avec le niveau fonctionnel 2016/2022.

**7-** Cliquer sur **Installer**. Le serveur va redémarrer automatiquement.

**5- Vérification du fonctionnement de la réplication :**

Une fois le serveur redémarré, la réplication va s'initialiser.

Maintenant que **srv-2025** est un DC fonctionnel, on croise les DNS pour la redondance :

- **Sur srv-2022** : DNS Principal = 127.0.0.1, DNS Secondaire = 192.168.10.252
- **Sur srv-2025** : DNS Principal = 127.0.0.1, DNS Secondaire = 192.168.10.251

**6- Tests de réplication (PowerShell) :**

- Vérifier l'état global de la réplication : 
```text
repadmin /replsummary
```
- Forcer la réplication sur tous les partenaires du DC local : 
```text
repadmin /syncall /AdeP
```
- Options importantes :
```text
/A : Sync toutes les partitions (All)

/d : Identifier les DC par DN plutôt que GUID

/e : Propager à travers la forêt entière (Enterprise)

/P : Pousser les modifications (Push) au lieu de les récupérer
```

**7- Visualiser graphiquement les liens de réplication générés :**

Ouvrir la console **"Sites et services Active Directory"** pour visualiser graphiquement les liens de réplication générés par le KCC (Knowledge Consistency Checker)

**Du côté Windows serveur 2022 :**

![Image: image_004](./Replication_Windows_AD_2022-2025_images/image_004.png)

**Du côté Windows serveur 2025 :**
**![Image: image_005](./Replication_Windows_AD_2022-2025_images/image_005.png)**