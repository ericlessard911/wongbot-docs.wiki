# Pre Signal Gate

## Fonctionnalite
Le module Pre Signal Gate est un gate qui décide si un signal devrait entraîner une ouverture de position (take_trade=TRUE). Il est appelé avant l'insertion d'un signal dans la table signals. Il vérifie plusieurs politiques : la politique de merge des brokers, la mémoire de performance (meilleur TF), les conflits de durée de TF et les conflits de direction opposée. Il retourne une décision finale sur l'ouverture de position.

## Aspects techniques
- Type de module : gate
- Inputs : symbol, timeframe, direction, confidence, rr
- Outputs : take_trade (TRUE/FALSE), reason, checks, signature
- Logique principale : Vérifie 4 critères principaux (broker, performance, durée TF, direction opposée). Si tous les critères sont validés, take_trade est TRUE. Sinon, FALSE.
- Dependances internes : utils.db_engine, utils.logger, sqlalchemy, datetime, ContextGateConfig, SignatureEnforcer
- Parametres de tuning : FUNDED_MODE (True/False), TIMEFRAME_DURATION_MIN (dictionnaire de durées par TF)
