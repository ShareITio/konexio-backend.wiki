Vous pouvez maintenant accorder à la fonction la permission d'accéder à la file d'attente et configurer le paramètre de file d'attente des lettres mortes.

Dans les propriétés de la fonction dans `template.yml`, ajoutez la configuration de la **DeadLetterQueue**. Sous Politiques, ajoutez **SQSSendMessagePolicy**. **SQSSendMessagePolicy** est un modèle de politique qui accorde à la fonction la permission d'envoyer des messages à une file d'attente.

```yaml
Ressources :
  MyQueue :
    Type : AWS::SQS::Queue
  getAllItemsFunction :
    Type : AWS::Sans serveur::Fonction
    Propriétés :
      CodeUri : ./
      Gestionnaire : src/handlers/get-all-items.getAllItemsHandler
      Durée d'exécution : nodejs10.x
      Taille de la mémoire : 128
      Temps mort : 60
      DeadLetterQueue :
        Type : SQS
        TargetArn : !GetAtt MyQueue.Arn
      Politiques :
        - SQSSendMessagePolicy :
            QueueName : !GetAtt MyQueue.QueueName
        - DynamoDBCrudPolicy :
            TableName : !Ref SampleTable
```

Engagez-vous et poussez le changement. Lorsque le déploiement est terminé, consultez la fonction dans la console pour voir la configuration mise à jour qui spécifie la file d'attente des lettres mortes.