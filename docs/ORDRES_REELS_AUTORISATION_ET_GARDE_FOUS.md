# Ordres réels — exigences avant toute connexion ou exécution

Le dépôt peut enseigner l’analyse, simuler des ordres et préparer une proposition d’ordre. Il ne prouve pas qu’un courtier est connecté et ne doit jamais présenter une intention de trade comme un ordre placé.

## Avant toute connexion
Obtenir le nom exact du courtier, son site officiel, confirmation d’accès depuis le Mali, documentation officielle, environnement de démonstration, type de compte, instruments autorisés et mécanisme officiel de connexion. Les identifiants/OTP/API secrets ne doivent jamais être envoyés dans une conversation ni commis dans Git.

## Avant chaque ordre réel
Exiger un résumé explicite à valider par le propriétaire : compte et environnement, symbole exact, sens, type d’ordre, quantité, prix/trigger, stop loss, take profit, risque monétaire estimé, devise, frais connus, expiration et conditions d’invalidation. Refuser d’envoyer l’ordre si une donnée manque, si le marché/instrument n’est pas confirmé ou si l’autorisation de placer cet ordre précis n’a pas été donnée.

## Contrôles
- Démo/paper par défaut; pas de levier suggéré sans formation et consentement éclairé.
- Stop et take profit sont des ordres conditionnels selon le courtier; slippage, gaps et liquidité peuvent modifier le résultat.
- Vérifier les contraintes du courtier (distance minimale, taille, horaires, mode netting/hedging) à partir de sa documentation.
- Enregistrer la demande, la validation humaine, l’accusé du courtier et l’état final sans écrire de secrets.
- Bouton d’arrêt et procédure de rapprochement des positions avant toute automatisation.
- Les calculs affichés sont des aides pédagogiques; aucune promesse de rendement.

## État actuel
Aucun courtier ou compte de l’utilisateur n’est identifié ou connecté dans le dépôt. La capacité d’envoyer des ordres réels n’est donc pas disponible. Prochaine étape : fournir le nom du courtier envisagé et choisir un compte démo.
