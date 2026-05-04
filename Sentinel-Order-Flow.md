# Order Flow

## Fonctionnalite

Le sentinel Order Flow détecte les flux d'ordres institutionnels en analysant les clusters de volume (zones d'accumulation/distribution), la pression delta et l'absorption intelligente. Il classe les phases ICT (Expansion, Structure, Liquidity, Accum, Trap, Expansion) en fonction du score pondéré. La direction bullish/bearish/neutral est déclenchée par les seuils de score pondéré (bullish > 0.55, bearish < 0.45) et la phase (forte/modérée/faible). Les conditions de déclenchement incluent des clusters d'achat/vente, des pressions acheteurs/vendeurs et des absorptions fortes/faibles.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : détection des clusters/delta/absorption -> scoring pondéré -> détermination de la direction via seuils et conviction symétrique
- Dependances internes : order_flow_engine, levels DB tables, market_filter
- Parametres de tuning : cluster_weight, delta_weight, absorption_weight, bullish_signal_threshold, bearish_signal_threshold
- Timeframes supportés : 5m, 15m, 1h, 4h (via filter explicit dans le code)