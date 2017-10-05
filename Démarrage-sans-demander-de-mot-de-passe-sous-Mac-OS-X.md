On peut autoriser un utilisateur à utiliser sudo sans saisir de mot de passe en lançant : 
```
sudo visudo
```

Il faut alors ajouter une ligne pour `monutilisateur` : 
```
monutilisateur ALL=(ALL) NOPASSWD: ALL
```
