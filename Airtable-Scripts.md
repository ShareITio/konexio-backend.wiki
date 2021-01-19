Ici sont stockés les Airtable script du projet pour sécuriser grâce à des tests unitaires, éviter toute perte de code et améliorer sa qualité.

On utilise ici [WebPack](https://webpack.js.org/configuration/) pour compiler nos scripts et modules en un seul fichier.

_TODO: definir webpack et son fonctionnement_

## Une compilation expérimentale

Il est possible de découper son scripte en plusieurs fichiers, puis de le compiler/optimiser en passant par **WebPack**.

Chacun des fichiers du dossier `airtable/src/scripts/` constituera un script différent regroupant chacune des dépendances requises par ce fichier. Il créera un dossier `airtable/dist/` regroupant chacune de ces entrées sous la forme `[name].bundle.js` avec "name", le nom du fichier de base excluant son extension.

Les variables d'environnement seront remplacés dans le scripte compilé par celle définie dans votre fichier dotenv.

## Déploiement

Pour déployer ces scripts, il suffira de l'effectuer manuellement en copiant puis collant chaque fichier compilés vers leurs emplacements Airtable script.

> Airtable ne propose pas encore de moyen de déploiement automatisé.