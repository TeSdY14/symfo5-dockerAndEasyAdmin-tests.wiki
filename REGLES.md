Quelques règles Symfony 

## Décider quelle abstraction utiliser pour les "constantes"
- Si la valeur est sensible (mots de passe, jetons API, etc.), utiliser le [stockage de chaîne secrète de Symfony](https://symfony.com/doc/current/configuration/secrets.html) ou un Vault ;

Listing
```
symfony console secrets:list --reveal
```
- Si la valeur est dynamique et que l'on doit pouvoir la modifier sans redéployer, utiliser une [variable d’environnement](https://symfony.com/doc/current/configuration.html#config-env-vars) ;

Listing
```
symfony console debug:container --env-vars
```
- Si la valeur peut être différente d’un environnement à l’autre, utiliser un [paramètre de conteneur](https://symfony.com/doc/current/service_container.html#service-parameters) ;

Listing
```
symfony console debug:container --parameters [--env=dev|test|prod]
```
- Pour tout le reste, stocker la valeur dans le code, comme dans une **constante de classe**.