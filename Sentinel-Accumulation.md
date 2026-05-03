# Accumulation

## Fonctionnalite

Le sentinel Accumulation détecte les zones de consolidation institutionnelle où les acheteurs institutionnels accumulent discrètement des positions avant des mouvements de prix majeurs. Il se concentre sur les interactions de support et les confirmations. Cette phase ICT correspond à "ACCUMULATION" pour le moteur de confluence.

Les conditions de déclenchement sont les suivantes : 
- Bullish : prix proche du support avec confirmation de volume et divergence RSI.
- Bearish : non spécifié dans le code.
- Neutral : prix ne se trouve pas à proximité du support, ou les confirmations sont insuffisantes.

## Aspects techniques

- Type de sentinel : contextuel
- Inputs : données OHLCV, niveaux DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), clés métas
- Logique principale : détection de support → scoring → attribution de direction (bullish si à support, neutral sinon)
- Dépendances internes : autres sentinels, tables levels DB, market_filter
- Paramètres de tuning : lookback, support_tolerance, volume_spike_threshold, rsi_period, min_emit_score, vwap_window
- Timeframes supportés : filtrage explicite dans le code (ex: lookback pour différents TFs)