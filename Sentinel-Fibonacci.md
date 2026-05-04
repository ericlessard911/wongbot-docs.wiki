# Fibonacci

## Fonctionnalite

Le sentinel Fibonacci détecte les niveaux de Fibonacci en fonction de la tendance à haut temps (HTF) et de la détection de swing réel. Il identifie les interactions entre le prix actuel et ces niveaux, en tenant compte de la phase structurelle (absorption, range, tendance). Le signal est bullish si le prix approche un niveau de retracement dans une tendance haussière, bearish si c'est un niveau d'extension dans une tendance baissière, et neutral si aucun niveau n'est proche ou si la tendance HTF n'est pas claire.

## Aspects techniques

- **Type de sentinel** : structurel
- **Inputs** : candles, niveaux DB, htf_bias, autres sentinels
- **Outputs** : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, interaction, HTF)
- **Logique principale** : détection de swing réel (fractale + BOS/CHOCH) → calcul des niveaux Fibonacci conditionnés à la tendance HTF → identification du niveau le plus proche → détection d'interaction et de phase → scoring basé sur la proximité
- **Dépendances internes** : market_filter, sentinels HTF, levels DB, gestionnaire de tendance
- **Paramètres de tuning** : swing_lookback, fractal_lookback, retracement_levels, extension_levels, proximity_threshold, htf_timeframe, min_score
- **Timeframes supportés** : tous (filtrage explicite dans le code via htf_timeframe)