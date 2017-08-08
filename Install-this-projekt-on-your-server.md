# Hier ist eine kleine Anleitung um das Webinterface auf dem eigenen Server (Ubuntu Server 16.04) zu installieren:

(vgl. https://symfony.com/doc/current/setup.html)

## Apache .htaccess
Apache muss .htaccess berücksichtigen

`vim /etc/apache2/apache2.conf`  
"AllowOverride None" to "AllowOverride All" for the directory of the webinterface.

## PHP7 installieren
`apt-get install php7.0`  

Eventuell müssen php7.0-xml und php7.0-pdo-mysql noch installiert werden.

## Symphony installieren
`mkdir -p /usr/local/bin`  
`apt-get install curl`  
`curl -LsS https://symfony.com/installer -o /usr/local/bin/symfony`  
`chmod a+x /usr/local/bin/symfony`  

## Symfony projekt von github installieren
### Projekt herunterladen
`cd /var/www/html/`  
`git clone https://github.com/Andreas-Bresch/vmailManage vmailManage`  

### Projektabhängigkeiten installieren
`cd vmailManage/`  
`composer install --no-interaction`  

### Gegebenenfalls Rechte anpassen
`chown -R www-data:www-data *`  

### Test
Bevor die Zugangsdaten eingegeben werden, kurz testen, ob die Regeln der .htaccess greifen (und nicht der Verzeichnisbaum angezeigt wird)  
https://mysystems.tld/vmailManage/web/

### Zugansdaten für die Datenbank anpassen
`vim app/config/parameters.yml`  

also in etwa so:

    parameters:  
        database_host: 'localhost'  
        database_port: '3306'  
        database_name: 'vmail'  
        database_user: 'vmail'  
        database_password: '*****'  
        mailer_transport: smtp  
        mailer_host: 127.0.0.1  
        mailer_user: null  
        mailer_password: null  
        secret: ****  

hier sollten die gleichen Parameter stehen, wie sie unter
`/etc/amavis/conf.d/50-user`
angegeben sind:

`@lookup_sql_dsn = ( ['DBI:mysql:database=vmail;host=127.0.0.1;port=3306', 'vmail', 'vmaildbpass']`

### Zugangsdaten zur Webseite anpassen, also hier beispielsweise für einen WebFrontend-Benutzer "andy":
`vim app/config/security.yml` 

    users:  
        andy:  
            password: ***  
            roles: 'ROLE_ADMIN'  

### Ggf. Cache löschen
`php bin/console cache:clear --no-warmup --env=prod`  

### Das Webfrontend kann nun aufgerufen werden
https://mysystems.tld/vmailManage/web/
