# Macd

## Fonctionnalite

Le sentinel MACD détecte les tendances de momentum via la ligne MACD, la ligne de signal et l'histogramme. Il identifie des signaux directionnels (bullish/bearish/neutral) en analysant les crossovers (croisement de la ligne MACD et de la ligne de signal) et les divergences (désalignement entre prix et MACD). La phase ICT correspond à EXPANSION (bullish crossover ou histogramme accélérant), DISTRIBUTION (bearish crossover ou histogramme décélérant), ACCUMULATION (divergence bullish détectée) ou NEUTRAL (aucun événement). Les conditions de déclenchement sont : bullish pour crossover bullish ou divergence bullish, bearish pour crossover bearish ou divergence bearish, neutral pour absence d'événement ou histogramme plat.

## Aspects techniques

- Type de sentinel : directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, tags, metrics)
- Logique principale : détection des crossovers/divergences → scoring basé sur la force et la récence → détermination de la phase et de la direction
- Dependances internes : autres sentinels lus, levels DB tables, market_filter
- Parametres de tuning : fast_period, slow_period, signal_period, divergence_lookback, crossover_strength_threshold, signature_min_score (dans _DEFAULT_PARAMS et params.get())
- Timeframes supportes : 1w, 1d, 4h, 1h, 60m (avec lookback adaptatif)
