Ce projet contient le code source et les fichiers de soutien pour l'application sans serveur (serverless application) que créé dans la console Lambda de AWS. Vous pouvez mettre à jour l'application à tout moment en validant et en appuyant sur les modifications dans ce dépôt GitHub.

Ce projet comprend les fichiers et dossiers suivants :

- airtable - Le code des Airtable Scripts
- src - Code pour la fonction Lambda de l'application.
- events - Événements d'invocation que vous pouvez utiliser pour invoquer la fonction.
- tests - Tests unitaires pour le code de l'application.
- template.yml - Un modèle SAM qui définit les ressources AWS de l'application.
- buildspec.yml - Un fichier de spécification de construction qui indique à AWS CodeBuild comment créer un paquet de déploiement pour la fonction.

L'application Lambda comprend deux piles AWS CloudFormation. La première pile crée le pipeline qui construit et déploie votre application.

Le pipeline crée une deuxième pile qui contient les ressources l'application, y compris les fonctions Lambda, API Gateway API, tables Amazon DynamoDB... Ces ressources sont définies dans le fichier `template.yml` de ce projet. Vous pouvez mettre à jour le modèle pour ajouter des ressources AWS par le biais du même processus de déploiement qui met à jour le code l'application. Vous pouvez consulter ces ressources dans la section **Ressources** de l'aperçu de l'application dans la console Lambda.

Pour une liste complète des opérations possibles, voir la [documentation sur les applications Lambda de l'AWS] (https://docs.aws.amazon.com/lambda/latest/dg/deploying-lambda-apps.html).