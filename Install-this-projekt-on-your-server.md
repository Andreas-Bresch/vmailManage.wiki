# Hier ist eine kleine Anleitung um das Webinterface auf dem eigenen Server (Ubuntu Server 16.04) zu installieren:

(vgl. https://symfony.com/doc/current/setup.html)

## PHP7 installieren
`apt-get install php7.0`  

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

### Zugansdaten für die Datenbank anpassen
`vim app/config/parameters.yml`  

### Zugangsdaten zur Webseite anpassen:
`vim app/config/security.yml`  
`users:`  
                                `andy:`  
                                    `password: ***`  
                                    `roles: 'ROLE_ADMIN'`  

### Ggf. Cache löschen:
`php bin/console cache:clear --no-warmup --env=prod`  

### Das Webfrontend ist nun unter der folgenden Adresse zu erreichen:
https://mysystems.tld/vmailManage/web/

