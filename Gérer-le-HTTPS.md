# Gérer le HTTPS

- Afin de pouvoir utiliser le protocole HTTPS sur vos sites, il faut ajouter un VirtualHost dans la configuration Apache. Ce VirtualHost écoute sur le port standard HTTPS (port 443).

- Il faut aussi générer des certificats SSL.

## Modifier la configuration Apache

On va travailler avec un VirtualHost HTTPS faisant correspondre à chaque domaine en `https://*.user.domain.com` au dossier `/var/www/html/*` lui correspondant.

On crée donc un fichier `~/dev/apache/user.conf` 

```
<VirtualHost *:443>
    ServerAdmin user@domain.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/www/html/%1
    ServerName user_hostname
    ServerAlias *.user.domain.com
    ErrorLog /var/log/dockersite/user.domain.com-error_log
    CustomLog /var/log/dockersite/user.domain.com-access_log dockersite
    SSLEngine on
    SSLCertificateFile /etc/apache2/dockersite/MyCompany/host.pem
    SSLCertificateKeyFile /etc/apache2/dockersite/MyCompany/host.key
</VirtualHost>
```

## Générer des certificats SSL

- *Depuis l'intérieur du container*, lancer les commandes suivantes, en adaptant les valeurs des variables `USER_COMPANY` et `USER_DOMAIN` à votre cas :

```
### VARIABLES ###
USER_COMPANY="MyCompany"
USER_DOMAIN="*.user.domain.com"
### /VARIABLES ###
mkdir /etc/apache2/dockersite/$USER_COMPANY
cd /etc/apache2/dockersite/$USER_COMPANY
openssl genrsa 2048 > host.key
openssl req -subj "/CN=$USER_DOMAIN/O=$USER_COMPANY/C=FR" -new -x509 -nodes -sha1 -days 3650 -key host.key > host.cert
openssl x509 -noout -fingerprint -text < host.cert > host.info
cat host.cert host.key > host.pem
chmod 400 host.key host.pem
```

**Remarque:** Il faudra ensuite relancer `dev-docker` pour que soient prises en compte les modifications