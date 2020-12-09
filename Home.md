# ACCUEIL 

## Commandes régulières : 

- ### Démarrer serveur Symfony (option '-d' => en tache de fond)
```
symfony server:start
``` 

- ### Arrêter le serveur Symfony (option '-d' => en tache de fond)
```
symfony server:stop
``` 

- ### Démarrer les services Docker (option '-d' => en tache de fond)
```
docker-compose up -d
``` 

- ### Arrêter les services Docker
```
docker-compose stop
``` 

- ### Voir l'état des services Docker (option '-a' => permet de voir aussi les services non exécutés)
```
docker-compose ps -a
``` 

- ### Ouvrir l'interface RabbitMQ 
```
symfony open:local:rabbitmq
``` 

- ### lancer des "workers" en arrière plan, cela permet par exemple de consommer les messages en queue automatiquement (L'option '--watch' signale à Symfony que la commande doit être redémarrée chaque fois qu'il y a un changement dans un des fichiers des répertoires listés : `/config/`, `/src/`, `/templates/`, `/vendor/`).
```
symfony run -d --watch=config,src,templates,vendor symfony console messenger:consume async
``` 

- ### Consommer les messages en attente (dans le "Queue" de RabbitMQ)
```
symfony console messenger:consume async -vv
``` 

- ### Ouvrir l'interface MailCatcher
```
symfony open:local:webmail
``` 