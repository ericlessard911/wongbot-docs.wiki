# Range Sweep Displacement Context

## Fonctionnalite

Ce sentinel detecte des patterns institutionnels formes par la compression de range, l'extraction de liquidite (sweep) et la confirmation par un mouvement institutionnel (displacement). Il identifie des phases de Structure (accumulation/distribution), Liquidity (break de zones), Accum (break up), Trap (break down) et Expansion (mouvement significatif). Le signal est bullish si le sweep brise une zone d'accumulation, bearish si le sweep brise une zone de distribution, et neutral si le pattern n'est pas complet.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys (setup_id, timeline)
- Logique principale : detection de setup → validation de sweep directionnelle → confirmation de displacement significatif
- Dependances internes : RangeCompressionContext, levels DB tables, market_filter
- Parametres de tuning : setup_timeout_bars, sweep_validation_bars, displacement_validation_bars, min_displacement_magnitude_pct
- Timeframes supportes : filter explicite dans le code (parametrable via timeframe)