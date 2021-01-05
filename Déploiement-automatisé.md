Le déploiement automatisé (CI/CD) de l'infrastructure AWS s'effectue grace à l'outil [AWS CodePipeline](https://aws.amazon.com/fr/codepipeline/).

![Schéma des étapes du pipeline](./pipeline.png)

### Les étapes 

Il se déroule en 4 étapes : Source, Build, Beta, Prod.
Si une étape est en échec, le déroulement du pipeline s’arrête et ne passe pas à l'étape suivante

| Etape | Description |
|--|--|
| Source | Récupération du code source GitHub. Un webhook est défini sur le repo. Il alerte le pipeline à chaque push sur la branch `develop`. Cette action enclanche le déroulement du Pipeline. |
| Build | Le fichier `buildspec.yml` est lu par AWS CodeBuild. Il va lancer les tests unitaires. Si aucune erreur est remontée, préparera les fichiers du projet pour les étapes de déploiements des changes. |
| Beta | Déploiement des modifications de la nouvelle version sur l’environnement de **développement**. |
| Prod | Si la nouvelle version est approuvée, les modifications sont déployées sur l’environnement de production. |

### Les paramètres du template.yml
Les paramètres du fichier `template.yml` sont à assigner dans la rubrique "Remplacements de paramètres" sur l'action `CreateChangeSet` des étapes Beta et Prod. 
Ils permettront de définir les variables d'environnements de nos fonctions AWS Lambda.
Ces paramètres sont à définir sous la forme d'un d'un fichier JSON.