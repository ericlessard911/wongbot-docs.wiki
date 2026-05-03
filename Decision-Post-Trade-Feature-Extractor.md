# Post Trade Feature Extractor

## Fonctionnalite

Ce module capture les métadonnées des trades (structure_age, informations de décision) à l'ouverture de position. Il sert de pont entre les décisions et les trades pour l'apprentissage neuronal. Appelé lors de la création d'un trade via le pipeline de décision.

## Aspects techniques

- Type : Extracteur de features
- Inputs : ID trade, symbole, timeframe, ID décision/signaux, prix d'entrée, SL/TP, taille de position, risque %, features neuronales
- Outputs : Enregistrement dans trade_neural_features (base de données)
- Logique principale :
  - Calcul des ratios (RR, distance SL/TP)
  - Préparation du dictionnaire de features
  - Sauvegarde en base avec gestion des conflits
  - Création de la table si absente
- Dependances : engine SQLAlchemy, logger, utils.db_engine
- Parametres de tuning : Aucun paramètre de tuning explicite dans le code (non specifie)