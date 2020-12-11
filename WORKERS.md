Consommer les Messages (Messenger) 
```
symfony console messenger:consume async -vv
```

- Lancer manuellement les workers en arrière plan : 
```
symfony run -d --watch=config,src,templates,vendor symfony console messenger:consume async
```
-> L’option `--watch` indique à Symfony que la commande doit être redémarrée chaque fois qu’il y a un changement dans un des fichiers des répertoires 
* '`/config/`' ; 
* '`/src/`' ; 
* '`/templates/`' ; 
* '`/vendor/`' 

NotaBene : Ne pas utiliser **-vv** afin d'éviter les doublons dans `server:log` (messages enregistrés et messages de la console).