## 
Le modèle d'application utilise le modèle d'application sans serveur AWS (AWS SAM) pour définir les ressources de l'application. AWS SAM est une extension de AWS CloudFormation avec une syntaxe plus simple pour configurer les ressources d'application sans serveur communes, telles que les fonctions, les déclencheurs et les API. Pour les ressources qui ne sont pas incluses dans la [spécification AWS SAM](https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md), vous pouvez utiliser les [types de ressources AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html).

Mettez à jour le fichier `template.yml` pour ajouter une file d'attente de lettres mortes à votre application. Dans la section **Resources**, ajoutez une ressource nommée **MyQueue** avec le type **AWS::SQS::Queue**.

```yaml
Ressources :
  MyQueue :
    Type : AWS::SQS::Queue
```

La file d'attente des lettres mortes est un endroit où Lambda envoie les événements qui n'ont pas pu être traités. Elle n'est utilisée que si vous invoquez votre fonction de manière asynchrone, mais elle est utile ici pour montrer comment vous pouvez modifier les ressources de votre application et la configuration des fonctions.

Engagez le changement et poussez.

```bash
my-application$ git commit -am "Add dead-letter queue."
my-application$ git push
```

**Pour voir comment le pipeline traite et déploie le changement**

1. Ouvrez la page [**Applications**](https://console.aws.amazon.com/lambda/home#/applications).
1. Choisissez votre candidature.
1. Choisissez **Déploiements**.

Lorsque le déploiement est terminé, affichez les ressources de l'application sur l'onglet **Aperçu** pour voir la nouvelle ressource.
