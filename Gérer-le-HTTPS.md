# Gérer le HTTPS
Afin de pouvoir utiliser le protocole HTTPS sur vos sites, il faut configurer apache pour écouter le port 443.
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
