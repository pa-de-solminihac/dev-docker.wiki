# Gérer le HTTPS
Afin de pouvoir utiliser le protocole HTTPS sur vos sites, il faut ajouter un vhosts dans la configuration apache (~/dev/apache/user.conf) pour écouter le port 443.
Il faut aussi générer des certificats SSL.

**Remarque:** Il faut relancer le service apache pour appliquer les modifications.

## Modifier la configuration apache (user.conf)

```
<VirtualHost *:443>
    ServerAdmin user@domain.com
    ServerName user.domain.com
    ServerAlias *.user.domain.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/www/html/%1
    SSLEngine on
    SSLCertificateFile /etc/apache2/dockersite/user.domain.com/host.pem
    SSLCertificateKeyFile /etc/apache2/dockersite/user.domain.com/host.key
</VirtualHost>
```

## Générer des certificats SSL

* Créer un dossier `user.domain.com` à côté de votre fichier de configuration apache (~/dev/apache2/user.conf)
* Depuis un terminal se placer dans ce nouveau dossier et lancer les commandes suivantes

Lorsque l'on vous demandera le common name, entrez : `*.user.domain.com`

```
openssl genrsa 2048 > host.key
openssl req -new -x509 -nodes -sha1 -days 3650 -key host.key > host.cert
openssl x509 -noout -fingerprint -text < host.cert > host.info
cat host.cert host.key > host.pem
chmod 400 host.key host.pem
```