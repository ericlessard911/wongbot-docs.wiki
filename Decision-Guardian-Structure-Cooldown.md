# Guardian Structure Cooldown

## Fonctionnalité
Helper pour appliquer un cooldown de confiance basé sur l'âge de la structure (BOS/CHOCH/MSS < 3 candles = confiance réduite). Optimisé avec cache mémoire et requête DB batch. Invoqué par les playbooks pour ajuster la confiance avant exécution des trades.

## Aspects techniques
- Type : Helper
- Inputs : symbol, timeframe, confidence
- Outputs : confidence ajustée
- Logique : 
  1. Récupère l'âge de la structure via DB/cache
  2. Applique penalty ratio selon timeframe
  3. Réduit confiance si age < seuil
- Dépendances : sqlalchemy, utils.logger, config.guardian_config_loader
- Paramètres : 
  - COOLDOWN_THRESHOLD_CANDLES = 3
  - TIMEFRAME_PENALTY_RATIOS (dictionnaire de ratios par timeframe)