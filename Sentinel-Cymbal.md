# Cymbal

## Fonctionnalite

Le Cymbal est un detecteur de patterns de liquideur et de rebond. Il identifie des mouvements de prix qui sweep (accumulent liquideur) dans une direction, puis reversent brutalement dans l'autre. Le pattern est caracterise par une phase d'expansion (reversal) apres une accumulation de liquideur.

Le sentinel emet un signal bullish (LONG) quand le prix sweep down (prend de la liquideur) puis reverse up. Il emet bearish (SHORT) quand le prix sweep up puis reverse down. Les conditions de declenchement sont:
- Sweep up (nouveau haut) suivi d'un reverse down (close < prev close)
- Sweep down (nouveau bas) suivi d'un reverse up (close > prev close)
- Reversal magnitude > ATR * factor
- Volume spike confirmant le rebond

## Aspects techniques

- Type de sentinel : structurel / directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : {'direction': 'LONG'/'SHORT', 'confidence': 0-1, 'phase': 'EXPANSION', 'tags': [...]}
- Logique principale : 
  1. Detecter le sweep (nouveau haut/bas)
  2. Verifier le reverse (close oppose au sweep)
  3. Valider magnitude vs ATR threshold
  4. Volume confirmation (boost de confiance)
- Dependances internes : BaseContextSentinel, market_filter, compute_atr
- Parametres de tuning : lookback_bars, min_bars, sweep_lookback, atr_period, reversal_atr_factor, volume_confirmation, volume_threshold, volume_weight, threshold
- Timeframes supportes : tous (via market_filter)
