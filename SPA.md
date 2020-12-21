# SINGLE PAGE APPLICATION

## Création
(depuis la racine du projet) 
### Création des répertoires pour la SPA
```
mkdir -p spa/src spa/public spa/assets/css
```
### Copie du répertoire contenant le style de l'application symfony : `spa/src` vers le répertoire des styles pour la SPA
```
cp assets/css/*.scss spa/assets/css/
```
### Se positionner à la racine du projet SPA 
```
cd spa
```

## Initialiser le `package.json`
```
yarn init - y
```

## Dépendances 
```
yarn add @symfony/webpack-encore @babel/core @babel/preset-env babel-presetpreact preact html-webpack-plugin bootstrap
```

### Penser à créer un `.gitignore` (`/node_modules`, `/public/`, `yarn-error.log`, `/app`)
### et faire la configuration de webpack.config.js 

## Exécuter la SPA dans le navigateur 
```
symfony server:start -d --passthru=index.html
``` 

**--passthru=** = indique au serveur web de transmettre toutes les requêtes HTTP au fichier `public/index.html` (`public/` est le répertoire par défaut du serveur web) 

## Pour COMPILER LES ASSETS (fichiers .css et .js) 
A chaque changement du code `coté Front` (react), lancer la commande 
```
yarn encore dev
```