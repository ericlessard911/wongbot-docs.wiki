# Candlestick

## Fonctionnalite
Le sentinel Candlestick détecte des motifs de bougies (ex: Three White Soldiers, Bullish Engulfing) pour émettre un signal de direction (bullish/bearish/neutral). Il opère en phase d'EXPANSION (forte tendance), ACCUMULATION (tendance naissante) ou TRAP (momentum baissier). Le signal bullish est déclenché si le score net (bull - bear) dépasse le seuil d'expansion (0.40), sinon neutral si le score net est inférieur au seuil neutre (0.10). Le signal bearish est émis pour des motifs baissiers avec score net négatif.

## Aspects techniques
- Type : structurel
- Inputs : données de motifs de bougies (bot_trading.candlestick_patterns), paramètres DB, filtres de marché
- Outputs : direction (bullish/bearish/neutral), confiance (0-0.75), phase (EXPANSION/ACCUMULATION/TRAP/STRUCTURE), métriques de confluence
- Logique principale : calcule les scores moyens de bull/bear, normalise par poids, détermine direction/phase selon seuils, applique weighting par âge des données
- Dependances internes : SentinelWeightingAdapter, market_type_filter, utils.db_engine
- Parametres de tuning : lookback_minutes (120), confluence_min_n (5), confidence_cap (0.75), neutral_threshold (0.10), expansion_threshold (0.40), score_multiplier (0.80), confidence_multiplier (0.90)
- Timeframes supportés : tous (filtrage par TF dans le code)