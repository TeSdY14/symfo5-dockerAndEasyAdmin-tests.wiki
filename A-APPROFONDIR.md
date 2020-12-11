Eviter des requêtes SQL avec les [ESIs (Edge Side Includes)](https://symfony.com/doc/current/http_cache/esi.html)
-> Un ESI est un moyen d’intégrer le résultat d’une requête HTTP dans une autre.

Le Listener **TwigEventSubscriber** injecte une variable globale dans Twig **avec tous les objets de conférence**, _et ce sur chaque page du site web_.

C’est probablement une excellente chose **à optimiser**. 

De nouvelles conférences ne seront pas ajoutées tous les jours => **et là, le code interroge la base de données pour récupérer exactement les mêmes données encore et encore**.

**_Il faudrait mettre en cache les _noms_ et les _slugs_ des conférences avec le cache Symfony_**, mais dès que possible, 

**SE PEUT REPOSER SUR LE ­SYSTEME DE MISE EN CACHE HTTP !!** 

Lorsque l'on veut mettre en cache un fragment d’une page, il suffit de le déplacer en dehors de la requête HTTP en cours en créant une sous-requête.

_ESI correspond parfaitement à ce cas d’utilisation. 

**Un ESI est un moyen d’intégrer le résultat d’une requête HTTP dans une autre**.