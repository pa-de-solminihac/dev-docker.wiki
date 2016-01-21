# FAQ

## Comment autoriser un registry local ?

* sous **archlinux** (ou manjaro), on édite le fichier `/lib/systemd/system/docker.service` pour ajouter `--insecure-registry host.domain.tld:5000` ainsi :
```
ExecStart=/usr/bin/docker daemon --insecure-registry host.domain.tld:5000 -H fd:// --exec-opt native.cgroupdriver=cgroupfs
```

* sous **debian**, voir le fichier `/etc/default/docker`

* sous **OS X** ou **Windows**, dev-docker s'en charge tout seul (en modifiant le fichier `/var/lib/boot2docker/profile`)