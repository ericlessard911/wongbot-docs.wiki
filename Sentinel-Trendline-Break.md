# Trendline Break

## Fonctionnalité

Ce sentinel détecte les ruptures de lignes de tendance (trendline) sur les données OHLCV. Il identifie si le prix a brisé une tendance haussière (bullish) ou baissière (bearish), ou reste neutre. La phase ICT est déterminée par la direction structurelle : une rupture haussière correspond à une phase d'expansion (breakout), une rupture baissière à une phase de trap (breakdown), et un neutre reste dans la phase de structure. Les conditions de déclenchement sont basées sur le type de rupture (break_downtrend/break_uptrend) et la direction structurelle calculée.

## Aspects techniques

- **Type de sentinel** : structurel
- **Inputs** : données OHLCV, niveaux DB, htf_bias, autres sentinels
- **Outputs** : direction (bullish/bearish/neutral), confiance (0-1), meta keys (pattern_name, metrics)
- **Logique principale** : détection des pivots → calcul de la validité de la ligne de tendance → scoring basé sur le nombre de contacts et la pente → détermination de la direction structurelle → pondération selon l'âge du signal
- **Dépendances internes** : market_filter, SentinelWeightingAdapter, levels DB
- **Paramètres de tuning** : lookback_bars, pivot_period, min_pivots, min_r_squared, break_threshold_pct, min_break_bars, signature_min_score
- **Timeframes supportés** : filtrage explicite via le paramètre timeframe