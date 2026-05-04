# Momentum Flow Engine

## Fonctionnalite

Le Momentum Flow Engine détecte les patterns de momentum en analysant les mouvements de prix et de force. Il s'inscrit dans la phase de Structure en identifiant les divergences entre prix et momentum, ainsi que les tendances à travers l'indicateur RSI. Le signal bullish est émis lorsque le momentum est positif et le RSI est en dessous de la zone surachetée (70), tandis qu'un signal bearish apparaît avec un momentum négatif et un RSI au-dessus de la zone sous-achetée (30). Le neutral est retourné en cas de faiblesse de momentum ou de RSI dans la zone neutre (30-70).

## Aspects techniques

- Type de sentinel : directionnel
- Inputs : données OHLC, paramètres RSI, seuils de divergence, résultats d'autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (momentum_pct, divergence_status)
- Logique principale : Calcul du momentum (prix actuel - prix N périodes), analyse de la divergence entre prix et momentum, calcul du RSI avec Wilder's smoothing. La confiance est normalisée entre les seuils min/max configurables.
- Dependances internes : utils.logger, utils.startup_patches, pandas, numpy
- Parametres de tuning : momentum_period, rsi_period, rsi_overbought, rsi_oversold, confidence_min_pct, confidence_max_pct
- Timeframes supportes : non specifie (aucun filter explicit dans le code)