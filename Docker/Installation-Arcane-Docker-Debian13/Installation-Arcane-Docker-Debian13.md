# Installation ARCANE (Docker) sur VM Debian 13
***ARCANE** est une solution open source complète pour gérer des  conteneurs Docker*

**Documentation :** [**https://getarcane.app/docs/get-started/installation**](https://getarcane.app/docs/get-started/installation)

## LAB - FORMATION TSSR 2026 :


### 1. Script d'installation Arcane et Docker :

  ```
sudo curl -fsSL https://getarcane.app/install.sh | sudo bash
  ```
![](images/image1.png)

### 2. Accès web Arcane :

- **Url :** <http://IP_du_serveur:3552>

- **Identifiants par défaut :**

  - **Username :** arcane
  - **Password :** arcane-admin

**Changement de mot de passe à la première connexion :**

- **Password :** MonMotDePasse

![](images/image2.png)

![](images/image3.png)

### 3. Installation d'un conteneur et création d'un nouveau « Projet » (Stack) :

![](images/image4.png)

**Exemple avec « uptime-kuma » et compose YAML** - (copier / coller dans l'éditeur ARCANE) :

```
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    volumes:
      - data:/app/data       # Répertoire pour stocker les données de l'application
    ports:
      - 3001:3001            # Port sur l'hôte Docker : Port interne au conteneur
    restart: always
volumes:                     # Créer automatiquement le volume
  data:
```
**Déploiement de la stack « uptime-kuma » :**

![](images/image5.png)

**Vérification du fonctionnement :**

![](images/image6.png)

**Accès à uptime-kuma depuis** (Port 3001 par défaut) **« <http://IP_du_serveur:3001> » :**

![](images/image7.png) 