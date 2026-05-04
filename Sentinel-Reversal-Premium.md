# Reversal Premium

## Fonctionnalite

Ce sentinel detecte les conditions prealables a un rebond premium (bearish) ou discount (bullish) en analysant les signaux pre-calculés depuis la base de donnees (market_structure, order_blocks, sweepflow). Il identifie si le prix se trouve dans une zone de premium (au-dessus de la moitie de la fourchette recente) ou discount (en dessous), en combinant les signaux MSS/BOS/CHoCH, les zones de demande/offre fraiches et les sweeps de liquidite. Le sentiment est valide en phase de REVERSAL pour le confluence engine.

Le bullish est declenche quand le prix est en discount, avec un MSS/BOS bullish, une zone de demande fraiche et un sweep low. Le bearish est declenche quand le prix est en premium, avec un MSS/BOS bearish, une zone d'offre fraiche et un sweep high.

## Aspects techniques

- Type de sentinel : contextuel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (mood, htf_bias, range_pct)
- Logique principale : detection de la position prix -> scoring des signaux contextuels (MSS/BOS/CHoCH, zones, sweeps) -> alignement avec le htf_bias -> ponderation par mood health
- Dependances internes : market_structure, order_blocks, sweepflow, market_filter, mood_manager
- Parametres de tuning : mood_enabled, max_signals_per_period, mood_lookback_bars, htf_enabled, htf_timeframe, min_score, lookback_bars
- Timeframes supportes : via htf_timeframe (par defaut 1h)
