# FAQ

## Comment autoriser un registry local ?

* sous **archlinux** (ou manjaro, ou système utilisant systemd)

Créer un fichier `/etc/systemd/system/docker.service` pour ajouter l'option `--insecure-registry host.domain.tld:5000` au démarrage du serveur docker :
```
[Service]
ExecStart=/usr/bin/dockerd --insecure-registry registry.domain.com:5000 -H fd://
```
Relancer le serveur docker : 
```
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```

* sous **debian**, voir le fichier `/etc/default/docker`

* sous **Ubuntu 16.04**, créer le fichier `/etc/docker/daemon.json` et ajouter :

```
{
    "insecure-registries" : [ "registry.domain.com:5000" ]
}
```
puis restart docker

```
sudo systemctl daemon-reload
sudo systemctl restart docker
```
* sous **OS X** ou **Windows**, dev-docker s'en charge tout seul (en modifiant le fichier `/var/lib/boot2docker/profile`)