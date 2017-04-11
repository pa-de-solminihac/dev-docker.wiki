# Vhosts génériques

## Description
Afin de faciliter le déploiement des vhosts, il est possible de créer un fichier générique avec des regex de base.
Cette configuration permet par exemple de dispatcher selon 4 modes :
* Les projets SmarCity
* Les projets Clemobile
* Les proxsites
* les autres projets

## user.conf (~/dev/apache2/user.conf)

```

LoadModule vhost_alias_module /usr/lib/apache2/modules/mod_vhost_alias.so
Options +FollowSymlinks

### SMARTCITY ###
<VirtualHost *:80>
    ServerAdmin user@quai13.com
    DocumentRoot /var/www/html/smartcity/
    ServerName smartcity.user.quai13.com
    ServerAlias *_sc.user.quai13.com
    ErrorLog "/var/log/dockersite/smartcity-error_log"
    CustomLog "/var/log/dockersite/smartcity-access_log" dockersite
</VirtualHost>

### CLEMOBILE ###
<VirtualHost *:80>
    ServerAdmin user@quai13.com
    DocumentRoot /var/www/html/clemobile/
    ServerName clemobile.user.quai13.com
    ServerAlias *_app.user.quai13.com
    ErrorLog "/var/log/dockersite/clemobile-error_log"
    CustomLog "/var/log/dockersite/clemobile-access_log" dockersite
</VirtualHost>

### PROXYS ###
<VirtualHost *:80>
    ServerAdmin user@quai13.com
    ServerName user.quai13.com
    ServerAlias proxy_*.user.quai13.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/www/html/proxys/%1
</VirtualHost>

### AUTRES SITES ###
<VirtualHost *:80>
    ServerAdmin user@quai13.com
    ServerName user.quai13.com
    ServerAlias *.user.quai13.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/www/html/%1
    ErrorLog /var/log/dockersite/error_log
    CustomLog /var/log/dockersite/access_log dockersite	
</VirtualHost>

```
# Personalisation
Il est tout à fait possible d'ajouter de nouveaux filtres, notamment pour gérer un site multilingue.

**Remarque:** L'ordre est important, il faut donc ajouter vos filtres avant le filtre général `##Autres sites`

## Exemple

```
### WP FR ###
<VirtualHost *:80>
    ServerAdmin user@quai13.com
    ServerName user.quai13.com
    ServerAlias mywp-*.user.quai13.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/www/html/mywp
</VirtualHost>

### WP DE ###
<VirtualHost *:80>
    ServerAdmin user@quai13.com
    ServerName user.quai13.com
    ServerAlias mywpde-*.user.quai13.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/www/html/mywp
</VirtualHost>
```


