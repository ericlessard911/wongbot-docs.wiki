# Order Flow Engine

## Fonctionnalite

Le sentinel Order Flow Engine détecte les patterns d'ordre institutionnels sans logique de phase/signal. Il analyse les clusters de volume (accumulation/distribution), la pression acheteur/vendeur (delta initiative) et l'absorption institutionnelle (move + acceptance). Il identifie les phases de Structure/Liquidity/Accum/Trap/Expansion via:

- Bullish: clusters de volume acheteurs > vendeurs, pression acheteur > seuil, absorption bullish
- Bearish: clusters de volume vendeurs > acheteurs, pression vendeur > seuil, absorption bearish
- Neutral: équilibre volume, pression neutre, absence de move significatif

## Aspects techniques

- Type: directionnel (bullish/bearish/neutral)
- Inputs: OHLCV, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), confidence (0-1), meta keys (clusters, delta_ratio, absorption_strength)
- Logique principale:
  1. Detection -> scoring -> direction
  2. Volume clusters: mean + X*std
  3. Delta pressure: close position + body size + volume weighting
  4. Absorption: move > consolidation_range*ratio
- Dependances internes: levels DB tables, market_filter, autres sentinels
- Parametres de tuning:
  - cluster_threshold_std
  - delta_pressure_threshold
  - absorption_move_vs_consolidation_ratio
  - absorption_strong_threshold
- Timeframes supportes: filter explicite dans le code (4h, 1h, 5m)
