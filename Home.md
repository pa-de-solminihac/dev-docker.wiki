# FAQ

## Comment autoriser un registry local ?

Pour autoriser un registry local sous *archlinux* (ou manjaro), on édite le fichier `/lib/systemd/system/docker.service` pour ajouter `--insecure-registry host.domain.tld:5000` ainsi :
```
ExecStart=/usr/bin/docker daemon --insecure-registry host.domain.tld:5000 -H fd:// --exec-opt native.cgroupdriver=cgroupfs
```

Sous *debian*, voir le fichier `/etc/default/docker`