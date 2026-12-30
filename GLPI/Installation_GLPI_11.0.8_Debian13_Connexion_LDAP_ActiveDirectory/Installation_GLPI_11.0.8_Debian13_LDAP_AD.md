# Installation de GLPI 11.0.8 sous Debian 13 et connexion LDAP Active directory Windows Serveur 2022

## LAB - FORMATION TSSR 2026 :


### 1. Configuration Debian 13.x 64bits avec VMWare Workstation Pro 26h1

```
  Ip : 10.0.0.200 /8
  GW : 10.0.0.2
  DNS : 10.0.0.250 1.1.1.1
  Nom : srv-glpi
```

### 2. Installation de GLPI 11.0.8 :

- **Installer les applications nécessaires :** 
```text
    sudo apt install apache2 mariadb-server php -y
```
- **Installer gestionnaire de processus PHP – FastCGI :** 
```text
    sudo apt install php-fpm -y
```
- **Installer toutes les dépendances PHP de base pour GLPI :**
```text 
    sudo apt install php-{mysql,mbstring,curl,gd,xml,intl,ldap,apcu,xmlrpc,zip,bz2,bcmath} -y
```
### 3. Préparation de la base de données

- **Connexion à maria-db :** 
```text
    sudo mariadb
```
- **Créer la base de données :** 
```text
    create database glpi_db;
```
- **Créer un utilisateur de base de données et lui donner des droits sur cette base de données :**
```text  
    grant all privileges on glpi_db.\* to admin_glpi@localhost identified by "MonMotDePasse";
```
### 4. Téléchargement de GLPI

- **Dans dossier temporaire /tmp) et télécharger la dernière version stable :**

```
    cd /tmp
    wget https://github.com/glpi-project/glpi/releases/download/11.0.8/glpi-11.0.8.tgz
```

- **Décompressez l'archive de GLPI directement dans le répertoire par défaut du service web qui est _/var/www/html_ :**  
```text
    sudo tar -xvzf glpi-11.0.8.tgz -C /var/www/html
```
- **Utilisateur des services web (nommé _www-data_) propriétaire de ces nouveaux fichiers :**  
```text 
  sudo chown -R www-data /var/www/html
```

### 5. Configuration du service web

- **Vérifier la version php :** 
```text
    php -v
```
- **Créer un virtualhost dans le service web spécialement dédié à GLPI :**

```
  sudo nano /etc/apache2/sites-available/glpi.conf
```

**Insérez le contenu suivant (basé sur la doc GLPI) une fois encore en adaptant à votre environnement au niveau du nom du serveur (ou l'IP si pas de DNS) et de la version de PHP (bien respecter la syntaxe) :**

```
<VirtualHost *:80>
    ServerName srv-glpi
    ServerAlias 10.0.0.200
    DocumentRoot /var/www/html
    Alias /glpi /var/www/html/glpi/public
    <Directory /var/www/html/glpi/public>
        Options -Indexes +FollowSymLinks
        Require all granted
        RewriteEngine On
        RewriteBase /glpi/
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule ^ index.php [QSA,L]
    </Directory>
    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost"
    </FilesMatch>
    ErrorLog ${APACHE_LOG_DIR}/glpi_error.log
    CustomLog ${APACHE_LOG_DIR}/glpi_access.log combined
</VirtualHost>
```

- **Activez les modules nécessaires pour que PHP-FPM fonctionne correctement avec apache :**  
```text
    sudo a2enmod proxy_fcgi setenvif
```
- **Activez ensuite un module apache qui permet de gérer les URL dynamiques et les redirections comme celles utilisées par GLPI :** 

```text
    sudo a2enmod rewrite
```
- **Activation de la configuration de PHP-FPM :** 
```text 
sudo a2enconf php\*-fpm
```
- **Désactiver le fichier de configuration par défaut :** 
```text 
sudo a2dissite 000-default.conf
```
- **Activer le fichier de configuration spécialement créé précédemment pour GLPI :**  
```text 
  sudo a2ensite glpi.conf
```
- **Redémarrer le service apache2 :** 
```text 
sudo systemctl restart apache2
```

### 6. Installation de GLPI via interface web

**Accédez à la machine depuis n'importe quel PC sur le même réseau en vous rendant à l'URL suivante :**

  - http://ip_ou_nom_de_votre_machine_glpi/glpi
  - <http://10.0.0.200/glpi/>

**Étapes d'installation :**

![](images/image1.png)

![](images/image2.png)

![](images/image3.png)

**Informations sur la base de données destinée à GLPI :**

![](images/image4.png)

**Sélectionnez la base de données dédiée à GLPI (précédemment créée) :**

![](images/image6.png)

![](images/image5.png)


- **Récapitulatif de l'installation et identifiants / rôles par défaut :**

  - **glpi/glpi** pour le compte administrateur
  - **tech/tech** pour le compte technicien
  - **normal/normal** pour le compte normal
  - **post-only/postonly** pour le compte postonly

![](images/image7.png)

### 7. Inventorier le serveur GLPI avec l'agent GLPI :

**Activer l'inventaire dans GLPI :**  
    
- **Menu :** « Administration », **sous-menu** « Inventaire », **cochez la case** « Activer l'inventaire » **et cliquez sur** « Sauvegarder ».

![](images/image8.png)

**Vérifier qu'elle est la dernière version disponible de l'agent GLPI sur GitHub :**  
  <https://github.com/glpi-project/glpi-agent/releases/latest>

**Une fois la version identifiée (Ici Debian), placez-vous dans** */tmp* **et téléchargez-la :**  

```
cd /tmp

wget https://github.com/glpi-project/glpi-agent/releases/download/1.18/glpi-agent-1.18-linux-installer.pl
```

**Exécutez ensuite le script pour installer l'agent :**

```
sudo perl glpi-agent-1.18-linux-installer.pl
```

**Pour le faire remonter tout de suite, saisir :**

```
sudo glpi-agent
```

<br/>

**![](images/image9.png)Vérification depuis l'interface Web**

### 8. Inventorier un serveur Windows 2022 avec l'agent GLPI : 

- Téléchargement de l'agent : GLPI-Agent-1.18-x64.msi
  
- <https://github.com/glpi-project/glpi-agent/releases/download/1.18/GLPI-Agent-1.18-x64.msi>


**Lancement du setup MSI, option « Typical » :**

![](images/image10.png)


**Adresse du serveur GLPI dans « Remote targets » :** 

<http://10.0.0.200/glpi/>

![](images/image11.png)


**Vérification de la communication sur le serveur Windows :**  
  <http://127.0.0.1:62354>

![](images/image12.png)

### 9. Connexion GLPI LDAP – Active Directory Windows Server 2022:

**Depuis le menu « Accueil » -> « Configuration » -> « Authentification » -> « Annuaires LDAP ».**  

*La documentation officielle de GLPI indique que le filtre de connexion et les champs d'identification sont spécifiques à Active Directory.*

- **Préconfiguration :** 

  Cliquer sur le lien « Active Directory ». Cela va préremplir automatiquement plusieurs champs importants, comme le filtre de connexion.

- **Nom :** Connexion-AD.

- **Serveur par défaut :** Laissez sur « Oui » si c'est un seul annuaire ou s'il est utilisé en priorité.

- **Actif :** Cocher cette case.

- **Serveur :** Adresse IP du contrôleur de domaine : 10.0.0.250

- **Port :** Laissez le port par défaut 389

- **Filtre de connexion :**

   Ce champ est automatiquement rempli grâce à la pré configuration Active Directory :
```text
 (&(objectClass=user)(objectCategory=person)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))
```
- **BaseDN :** Récupération depuis l'éditeur d'attributs Active directory :  
```text
  OU=SERVICES,DC=max-tssr,DC=lan
```
- **Utiliser bind :**

   Choisir « Oui ». Le serveur LDAP authentifie le client et, si l'authentification réussit, lui permet d'accéder au serveur LDAP.
- **DN du compte (pour les connexions non anonymes) :**

   Saisir le Distinguished Name (DN) de l'utilisateur créé exprès. Récupération du DN depuis l'éditeur d'attributs utilisateur :  
```text
    CN=glpi ldap,OU=Connecteurs,OU=SERVICES,DC=max-tssr,DC=lan
```
- **Mot de passe du compte :** Mot de passe de l'utilisateur « <glpi-ldap@max-tssr.lan> »

- **Champ de l'identifiant :** 

  C'est l'attribut que les utilisateurs utiliseront pour se connecter.  
  Pour Active Directory, c'est « **samaccountname** » (Correspond au nom de connexion).
- **Champ de synchronisation :** 

    C'est l'identificateur global unique qui permet d'identifier un objet d'un annuaire Active Directory.
    Pour Active Directory, c'est « **objectguid** »

![](images/image13.png)

**Tester la connexion LDAP :**

![](images/image14.png)

### 10. Importer les utilisateurs depuis Active Directory :

**Depuis le menu** « Administration » > « Utilisateurs » > « Liaison annuaire LDAP »  
  \> « Importation de nouveaux utilisateurs »

![](images/image15.png)

**« Rechercher » et « Action » > « Importer » :**

![](images/image16.png)


![](images/image17.png)

**Vérification de l'import depuis le menu** « *Administration* » > « *Utilisateurs* » :

![](images/image18.png)

**Test de connexion avec l'utilisateur** « *nicolas.brunet* » **appartenant à l'O.U** « *Tech-Adminsys* » **de l'A.D :**

![](images/image19.png)

![](images/image20.png)