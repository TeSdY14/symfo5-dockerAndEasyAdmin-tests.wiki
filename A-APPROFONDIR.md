Eviter des requêtes SQL avec les [ESIs (Edge Side Includes)](https://symfony.com/doc/current/http_cache/esi.html)
-> Un ESI est un moyen d’intégrer le résultat d’une requête HTTP dans une autre.

```
Le listener **TwigEventSubscriber** injecte une variable globale dans Twig 

avec `tous les objets de conférence`, _et ce sur chaque page du site web_.

C’est probablement une excellente chose à optimiser. 

Vous n’ajouterez pas de nouvelles conférences tous les jours, 
**donc le code interroge la base de données pour récupérer exactement les mêmes données encore et encore**.

**_Nous pourrions vouloir mettre en cache les noms et les slugs des conférences avec le cache Symfony_**, 

mais dès que possible, 

**C'EST SE REPOSER SUR LE ­SYSTEME DE MISE EN CACHE HTTP !!** 

Lorsque l'on veut mettre en cache un fragment d’une page, 

il suffit de le déplacer en dehors de la requête HTTP en cours en créant une sous-requête.

_ESI correspond parfaitement à ce cas d’utilisation. 

Un ESI est un moyen d’intégrer le résultat d’une requête HTTP dans une autre_.
```