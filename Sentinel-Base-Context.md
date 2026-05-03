# Base Context

## Fonctionnalite

Ce sentinel detecte les phases du marche (LIQUIDITY, TRAP, EXPANSION, ACCUMULATION, STRUCTURE) en analysant les candles, les niveaux de prix, et les signaux d'autres sentinels. Il fournit un contexte market pour les playbooks ICT, sans generer de signal directionnel directement. Les conditions declencheuses pour bullish/bearish/neutral sont determinees par l'analyse des phases et des divergences detectees via les utilities partagees.

## Aspects techniques

- Type de sentinel : contextuel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (timestamp, tags, metrics)
- Logique principale : detection de phase via PhaseDetector -> scoring -> direction selon phase et divergences
- Dependances internes : PhaseDetector, levels DB, market_filter
- Parametres de tuning : _DEFAULT_PARAMS, params.get(), variables MAJUSCULES comme lookback, max_signals_per_period
- Timeframes supportes : filter explicite dans fetch_candles (300 candles par defaut)
