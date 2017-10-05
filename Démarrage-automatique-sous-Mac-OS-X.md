# Démarrage automatique à l'ouverture de la session

1. Récupérer le [script de démarrage](https://raw.githubusercontent.com/pa-de-solminihac/dev-docker/master/sample/com.pa-de-solminihac.dev-docker.plist)

2. Remplacer `/path/to/dev-docker` par le *chemin absolu* vers votre dossier `dev-docker`

3. Enregistrer le fichier obtenu dans `~/Library/LaunchAgents/com.pa-de-solminihac.dev-docker.plist`

4. Activer le lancement au démarrage de la session en exécutant cette commande : 
```
launchctl load ~/Library/LaunchAgents/com.pa-de-solminihac.dev-docker.plist
```

5. Il faut ensuite s'assurer que le script pourra bien démarrer sans demander de mot de passe : [Démarrage sans demander de mot de passe sous Mac OS X](https://github.com/pa-de-solminihac/dev-docker/wiki/D%C3%A9marrage-sans-demander-de-mot-de-passe-sous-Mac-OS-X)