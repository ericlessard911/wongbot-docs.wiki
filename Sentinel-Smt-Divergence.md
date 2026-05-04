# Smt Divergence

## Fonctionnalite

Le sentinel SMT Divergence detecte les divergences structurelles entre instruments correles ou inversement correles (ex: BTCUSDT vs ETHUSDT). Il produit un signal contextuel institutionnel utilisable par les playbooks / orchestrators. Ce signal est particulierement pertinent en phase de DISTRIBUTION (bearish) ou ACCUMULATION (bullish), en detectant des divergences de prix, de volume ou de liquidite entre pairs. Les conditions declencheuses sont:

- Bullish: divergence de prix en phase de distribution, confirmation de sweep, liquidite forte
- Bearish: divergence de prix en phase d'accumulation, confirmation de close, liquidite faible
- Neutral: absence de divergence significative, relation de correle invalidée, ou seuils de confiance non atteints

## Aspects techniques

- Type de sentinel: structurel / contextuel
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), confiance (0-1), meta keys (peer_symbol, event_type)
- Logique principale:
  1. Detection de pivots (high/low) avec scoring de qualite (prominence, excursion)
  2. Calcul de divergence_strength via mismatch de mouvement principal vs peer
  3. Evaluation de temporal_alignment et peer_non_confirmation
  4. Calcul de location_score et premium_discount_state
- Dependances internes: levels DB tables, market_filter, sentinels de correle
- Parametres de tuning:
  - lookback_bars (240)
  - min_pivot_prominence_atr (0.20)
  - min_divergence_strength (0.40)
  - min_temporal_alignment_score (0.35)
- Timeframes supportes: 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 1w
