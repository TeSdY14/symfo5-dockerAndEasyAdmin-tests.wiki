# Commandes personnelles dans Symfony : 

## "Créer" une commande 
```
symfony console make:command app:comment:cleanup
```
ceci va créer la classe : _**CommentCleanupCommand **_ (_App\Command_)

Adapté le code afin de répondre à une action 

## Exécuter la commande 
```
symfony console app:comment:cleanup
```