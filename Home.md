# FAQ

## Comment autoriser un registry local ?

* sous **archlinux** (ou manjaro, ou système utilisant systemd), on crée un fichier `/etc/systemd/system/docker.service` pour ajouter `--insecure-registry host.domain.tld:5000` ainsi :
```
[Service]
ExecStart=/usr/bin/docker daemon --insecure-registry registry.domain.com:5000 -H fd://
```

* sous **debian**, voir le fichier `/etc/default/docker`

* sous **OS X** ou **Windows**, dev-docker s'en charge tout seul (en modifiant le fichier `/var/lib/boot2docker/profile`)