La compilation des Airtable Scripts est exécuter à partir du template [airscript-template](https://github.com/ShareITio/airscript-template).
Ce template utilise [Rollup](https://rollupjs.org/guide/en/), un "module bundler" pour JavaScript qui compile des petits morceaux de code en quelque chose de plus grands et complexe. 
Dans notre cas une application Airtable Script.

Airscript-template est configuré pour compiler les scripts en un format intelligible par [Airtable](https://airtable.com). Cela en incluant trois fonctionnalités importantes :

- Le chargement de dépendance local 
- Le chargement de modules Node
- La définition de variables d'environnement

## Point d'entrée des scripts

Les scripts à générer doivent être localisés dans le dossier `/src/scripts`. Le lancement de la compilation chargera directement chacun de ces scripts et intégrera les imports aussi bien local que provenant de `node_modules`.


## Variables d'environnement

Notre configuration intègre [Dotenv](https://www.npmjs.com/package/dotenv). Il suffit de créer à la racine un fichier `.env` et d'y définir chacune de nos variables.

Ces variables se trouveront dans le code sous les attributs `process.env.*` qui lors de la génération du code sera remplacé par leurs valeurs en chaîne de caractères.

## Lancement de la compilation

Deux commandes sont mises à disposition pour lancer la compilation :


```shell
$ npm run build
```
Compile les sources


```shell
$ npm run watch
```
Surveille les fichiers dans le `/src` et recompile à chaques modifications


Les fichiers compilés se trouveront dans le dossier `/dist`.
