# Cycle Flow Engine

## Fonctionnalite

Le Cycle Flow Engine détecte les phases de cycle (accumulation, expansion, distribution) en analysant les tendances, la divergence, la compression et la structure de marché. Il émet une direction (bullish/bearish/neutral) avec une confiance calculée via une combinaison de scores de tendance, de moment, de divergence et de transitions de phase. Les conditions de déclenchement sont basées sur la force de la tendance, l'alignement du moment, et la validation des structures de marché.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : détection de tendance -> scoring -> direction via fusion de scores et transitions de phase
- Dependances internes : market_structure, levels DB, guardian_state
- Parametres de tuning : w_1h, w_4h, w_1d, compression_boost, expansion_bias, etc. (dans _DEFAULT_PARAMS et params.get())
- Timeframes supportes : 1h, 4h, 1d (filter explicite dans le code)