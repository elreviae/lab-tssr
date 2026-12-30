# Guide de Migration GLPI : v10.0.10 → v11.0.6

## LAB - FORMATION TSSR 2026 :

### Étape 1 : Prérequis système (Extensions PHP)

**La version 11 est plus exigeante. On installe toutes les dépendances d'un coup.**

```text

   sudo apt update && sudo apt install -y \\
   php8.2-bcmath php8.2-bz2 php8.2-curl php8.2-gd php8.2-intl \\
   php8.2-ldap php8.2-mbstring php8.2-mysql php8.2-opcache \\
   php8.2-xml php8.2-zip php8.2-apcu

   sudo apt install libapache2-mod-php8.2
```
- **Action : Redémarrez Apache : sudo systemctl restart apache2**

###

### Étape 2 : Sauvegardes

**Ne jamais sauter cette étape. En cas d'échec, vous pourrez revenir en arrière.**

1. **Affichage des informations du fichier** _config_db.php_  
```bash
   cat /var/www/html/glpi/config/config_db.php  
```
2. **Base de données :**  
```bash
   mysqldump -u \[utilisateur\] -p \[nom_bdd\] > /root/backup_glpi_v10.sql  
 ```
3. **Fichiers :**  
```bash
   cp -r /var/www/html/glpi /var/www/html/glpi_backup_v10**
```
###

### Étape 3 : Téléchargement de la version 11.0.6


```bash
cd /tmp

wget [**https://github.com/glpi-project/glpi/releases/download/11.0.6/glpi-11.0.6.tgz**](https://github.com/glpi-project/glpi/releases/download/11.0.6/glpi-11.0.6.tgz)


tar -xvzf glpi-11.0.6.tgz
```
**\# Le nouveau code est maintenant dans /tmp/glpi**

### Étape 4 : Préparation des dossiers

**On met de côté vos données pour ne pas les supprimer, puis on remplace le code.**

1. **Isoler les données** :  
```bash
   mkdir /tmp/glpi_data  
   mv /var/www/html/glpi/config /tmp/glpi_data/  
   mv /var/www/html/glpi/files /tmp/glpi_data/  
   mv /var/www/html/glpi/marketplace /tmp/glpi_data/  
```
2. **Vider l'ancien code :**  
```bash
   rm -rf /var/www/html/glpi/\*  
```
3. **Déployer le nouveau code :** 
```bash
   cp -r /tmp/glpi/\* /var/www/html/glpi/  
```

4. **Restaurer vos données :**  
```bash
   rm -rf /var/www/html/glpi/config /var/www/html/glpi/files /var/www/html/glpi/marketplace  
   mv /tmp/glpi_data/\* /var/www/html/glpi/**
```

### Étape 5 : Configuration Apache (Dossier /public)

**C'est le point critique pour la sécurité de la v11.**

**NOTE :** Adapter le fichier _\*.conf_ en fonction des besoins ou alors dans un fichier _\*.conf_ dédié à l'application. Par exemple : _glpi.conf_

1. **Editer le fichier :**
```bash
   nano /etc/apache2/sites-available/000-default.conf  
```
2. **Configurer comme suit :**


```bash
<VirtualHost *:80>
    DocumentRoot /var/www/html/glpi/public
    <Directory /var/www/html/glpi/public>
        AllowOverride All
        Require all granted
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
</VirtualHost>

```
3. **Activer le module et redémarrer :** 
```bash 
   sudo a2enmod rewrite  
   systemctl restart apache2**
```
### Étape 6 : Création du fichier .htaccess manquant

**Si le fichier n'a pas été copié, GLPI affichera une erreur.**

1.
```bash
nano /var/www/html/glpi/public/.htaccess  
```
2. **Collez ceci :**
```bash
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ index.php [QSA,L]
</IfModule>


```

3. **Droits :**
```bash
chown -R www-data:www-data /var/www/html/glpi**
```
### Étape 7 : Mise à jour de la base de données

**On utilise la ligne de commande (CLI) pour éviter les coupures.**


 ```bash
cd /var/www/html/glpi

php bin/console db:update
 ```

**\# Répondez "y" (yes) aux questions posées.**

### Étape 8 : Nettoyage et vérifications finales

1. **Sécurité :** 
 ```bash
rm -rf /var/www/html/glpi/install/  
 ```
2. **Connexion :** 

      **Allez sur :** [http://votre-ip/](http://votre-ip/)

3. **Vérification Système :** Menu Configuration > Générale > Système.
   - **Vérifiez que tout est au vert.**
   - **Si les fuseaux horaires (Timezones) sont en rouge, lancez :**  
    ```bash
     mysql_tzinfo_to_sql /usr/share/zoneinfo | mariadb -u root -p mysql

   ```
## Points à vérifier après la migration :

- **Plugins :**

  Allez dans Configuration > Plugins et mettez-les à jour (ils sont souvent désactivés par sécurité).  

- **Actions automatiques :** 

   Vérifiez que la tâche Cron tourne toujours (crontab -e).  


- **Logs :** 

   Surveillez les premières heures : 
    ```bash
   /var/www/html/glpi/files/\_log/php-errors.log 
    ```