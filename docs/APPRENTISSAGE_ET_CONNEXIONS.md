# Parcours de trading, apprentissage et connexions

État : cadrage à compléter. Mise à jour : 2026-11-28.

## Objectif pédagogique
Apprentissage progressif : fonctionnement des marchés; choix et vérification d’un courtier; création et sécurisation d’un compte; ordres au marché/limite/stop; lecture de graphiques et chandeliers; tendances, supports/résistances, volume et indicateurs; gestion du risque; journal; démonstration en compte démo; revue des résultats.

Les plateformes, règles, produits et disponibilités changent selon le pays. Vérifier les sources officielles actuelles et l’éligibilité depuis le Mali avant toute ouverture de compte ou dépôt. Ne jamais transmettre mot de passe, code OTP, clé API secrète ou phrase de récupération.

## Marchés à couvrir
Forex et indices; or et argent; métaux industriels; énergie; actions; ETF; crypto uniquement si demandé et légalement accessible. Distinguer spot, CFD, futures et autres produits à effet de levier. Afficher fuseau, horodatage, devise, fournisseur, délai éventuel et limites des données.

## Analyse et préparation d’un scénario
Pour chaque actif : contexte et calendrier des nouvelles; tendance et structure multi-échelle; niveaux; hypothèse haussière et baissière; invalidation; volatilité; risque maximal fixé par l’utilisateur; taille théorique calculée à partir de la distance au stop; ratio rendement/risque; scénario sans entrée. Les chiffres sont pédagogiques, pas une promesse de résultat.

## Stops, take profit et exécution
Le système peut expliquer et calculer des niveaux proposés selon une règle explicitement choisie. Il ne doit pas placer, modifier ou annuler un ordre réel sans connexion autorisée, instrument et compte confirmés, validation explicite de chaque ordre et contrôle final. Prioriser environnement démo/paper trading. Ne jamais automatiser des ordres réels par défaut. Un stop n’assure pas le prix d’exécution en cas de gap ou de faible liquidité.

## Registre des connexions à préparer
- Graphiques : TradingView (visualisation et alertes; vérifier fonctions/API et conditions du compte).
- Courtiers : demander nom du courtier choisi, disponibilité Mali, type d’instrument, compte démo, documentation officielle des ordres et accès API.
- Actualités : sources économiques officielles, calendriers macroéconomiques et données de prix avec licence/retard connus.
- Analyse historique : choisir format et fournisseur de données Forex/métaux; confirmer licence, fréquence et symbole.
Aucun compte n’est connecté par ce document. Secrets uniquement dans un gestionnaire sécurisé ou variables d’environnement hors dépôt.

## Références GitHub à évaluer avant intégration
Ces projets ne sont pas importés : vérifier activité, licence, sécurité, dépendances et adéquation avant copie.
- [kernc/backtesting.py](https://github.com/kernc/backtesting.py) — moteur Python de backtest; bonne base pédagogique sur séries OHLC.
- [ccxt/ccxt](https://github.com/ccxt/ccxt) — API unifiée d’échanges crypto; ne couvre pas le forex traditionnel et ne doit pas être utilisé pour exécuter un ordre réel sans garde-fous.
- [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) — skills actuellement référencés dans ce dépôt; examiner provenance/licence avant toute évolution.
- [pandas-ta](https://github.com/twopirllc/pandas-ta) — indicateurs techniques Python; vérifier compatibilité et licence.
Ne pas cloner ou copier le code de dépôts tiers dans ce dépôt avant revue de licence et de sécurité.

## Informations manquantes pour poursuivre
1. Plateforme/courtier envisagé et lien officiel.
2. Marchés prioritaires : Forex, XAUUSD/or, argent ou autres.
3. Langue et rythme des leçons; niveau de départ.
4. Démarrer uniquement avec compte démo/paper (recommandé).
5. Pays et documents d’identification acceptés selon le courtier.
6. Si graphiques/alertes suffisent ou si tu veux un outil d’analyse local.
