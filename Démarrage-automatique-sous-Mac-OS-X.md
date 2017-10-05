# Démarrage automatique à l'ouverture de la session

1. Récupérer le [script de démarrage](https://raw.githubusercontent.com/pa-de-solminihac/dev-docker/master/sample/com.pa-de-solminihac.dev-docker.plist)

2. Remplacer `/path/to/dev-docker` par le *chemin absolu* vers votre dossier `dev-docker`

2. Enregistrer le fichier obtenu dans `~/Library/LaunchAgents/com.pa-de-solminihac.dev-docker.plist`

3. Activer le lancement au démarrage de la session en exécutant cette commande : 
```
launchctl load ~/Library/LaunchAgents/com.pa-de-solminihac.dev-docker.plist
```
