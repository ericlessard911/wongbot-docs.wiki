# Momentum Shift

## Fonctionnalite

Le sentinel Momentum Shift détecte les changements de momentum via les variations rapides de l'RSI et les crossovers MACD. Il identifie des phases ICT (Structure/Liquidity/Accum/Trap/Expansion) en analysant la direction du momentum. Bullish est déclenché quand RSI monte > seuil et MACD confirme, bearish quand RSI baisse < seuil et MACD confirme. Neutral si aucune condition n'est remplie.

## Aspects techniques

- Type: directionnel
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), score (0-1), tags (momentum_shift_*, shift_type_*)
- Logique: calcul RSI/MACD shifts → normalisation → scoring → phase classification (EXPANSION/ACCUMULATION/TRAP/STRUCTURE)
- Dependances: MomentumFlowEngineV2, levels DB, market_filter
- Parametres: rsi_shift_min, rsi_shift_strong, macd_shift_confirmation, phase_expansion_threshold, guardian_stress_penalty, shift_normalize_min/max
- Timeframes: supportés via paramètres (non hardcoded)