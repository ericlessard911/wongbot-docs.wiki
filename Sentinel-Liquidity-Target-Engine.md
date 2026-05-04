# Liquidity Target Engine

## Fonctionnalite

Ce sentinel detecte des cibles de liquidite (EQH/EQL, sessions, gaps) en analysant les extremums, la structure microstructurelle et les volumes. Il identifie des zones de concentration de liquidite (EQH/EQL), des niveaux de session (asia/london/nyc), et des voids de liquidite (gaps). Le signal est directionnel (bullish/bearish/neutral) selon la position par rapport au prix actuel, avec une confiance calculée via des facteurs de volume, de touches et de decay.

Les conditions declencheuses sont :
- EQH/EQL avec au moins 2 touches dans une fenetre de 20 bougies
- Niveaux de session avec au moins 1 touche dans une fenetre de 10 bougies
- Gaps avec au moins 1 touche dans une fenetre de 10 bougies

Le sentiment est neutral par defaut, mais le signal peut etre bullish/bearish selon la position par rapport au prix actuel (nearest_above/nearest_below).

## Aspects techniques

- Type : structurel / liquidity
- Inputs : candles, levels DB, htf_bias, sentinels de session
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (trap_risk, micro_score)
- Logique principale : detection d'extremums -> scoring via volume/touches/decay -> clustering -> identification des cibles proches/lointaines
- Dependances internes : market_filter, levels DB, sentinels de session
- Parametres de tuning : MIN_CANDLES (dans _get_min_candles), bases du fill_probability (dans _estimate_fill_probability), tolerance (0.0015 dans _detect_equal_extremes)
- Timeframes supportes : 1w, 1d, 4h, 1h, 5m (via _get_min_candles)