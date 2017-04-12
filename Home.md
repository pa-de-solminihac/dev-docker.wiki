# FAQ

## Hébergements HTTPS avec certificat SSL wildcard autosigné

On peut travailler avec un VirtualHost HTTPS faisant correspondre à chaque domaine en `https://*.user.domain.com` au dossier `/var/www/html/*` lui correspondant.

Pour cela il faut d'abord disposer d'un certificat SSL wildcard.

### Génération d'un certificat SSL wildcard autosigné
```
USER_COMPANY="MyCompany"
USER_DOMAIN="*.user.domain.com"
# generate self signed wildcard certificate
mkdir /etc/apache2/dockersite/$USER_COMPANY
cd /etc/apache2/dockersite/$USER_COMPANY
openssl genrsa 2048 > host.key
openssl req -subj "/CN=$USER_DOMAIN/O=$USER_COMPANY/C=FR" -new -x509 -nodes -sha1 -days 3650 -key host.key > host.cert
openssl x509 -noout -fingerprint -text < host.cert > host.info
cat host.cert host.key > host.pem
chmod 400 host.key host.pem
```

### Exemple de VirtualHost HTTPS avec certificat wildcard autosigné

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

Pensez à relancer `dev-docker` après avoir effectué cette configuration.


## Comment autoriser un registry local ?

* sous **archlinux** (ou manjaro, ou système utilisant systemd)

Créer un fichier `/etc/systemd/system/docker.service` pour ajouter l'option `--insecure-registry host.domain.tld:5000` au démarrage du serveur docker :
```
[Service]
ExecStart=/usr/bin/docker daemon --insecure-registry registry.domain.com:5000 -H fd://
```
Relancer le serveur docker : 
```
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```

* sous **debian**, voir le fichier `/etc/default/docker`

* sous **OS X** ou **Windows**, dev-docker s'en charge tout seul (en modifiant le fichier `/var/lib/boot2docker/profile`)