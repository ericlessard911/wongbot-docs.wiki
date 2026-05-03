# Adaptive Confidence Threshold

## Fonctionnalite
Le module `adaptive_confidence_threshold.py` ajuste dynamiquement le seuil de confiance en fonction du type de marché (crypto vs forex) et du timeframe. Cela permet d'améliorer l'acceptation des trades en tenant compte des distributions bimodales des scores de confiance. Le module est invoqué par `validate_confidence_against_threshold` pour évaluer si un signal dépasse le seuil adapté.

## Aspects techniques
- Type de module : helper
- Inputs : `symbol`, `market_type`, `timeframe`
- Outputs : `(threshold: float, reason: str)`
- Logique principale : 
  1. Détection automatique du type de marché
  2. Sélection du seuil basé sur le marché et timeframe
  3. Ajustement du seuil selon le timeframe
- Dependances internes : `detect_market_type`
- Parametres de tuning : `_DEFAULT_PARAMS` (non spécifié), `params.get()` (non spécifié), variables MAJUSCULES : `forex_pairs`