# Displacement

## Fonctionnalite

Le sentinel Displacement détecte les mouvements de prix rapides (displacement) indiquant une activité institutionnelle. Il distingue les mouvements réels des retours ou bruits de volatilité.

Phase ICT : Structure/Liquidity/Accum/Trap/Expansion. Le sentinel se concentre sur la détection de mouvements de structure réels (BOS) avec confirmation de volume et alignement avec le trend HTF.

Conditions : 
- Bullish : mouvement haussier aigu avec volume accru
- Bearish : mouvement baissier aigu avec volume accru
- Neutral : absence de mouvement significatif ou validation insuffisante

## Aspects techniques

- Type : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : 
  1. Detection de BOS (Break of Structure) avec volume
  2. Verification de la continuite du mouvement (min_displacement_bars)
  3. Validation contre les retracements
  4. Confirmation de volume (volume_threshold)
  5. Alignement avec le trend HTF
- Dependances internes : VolatilityManager, market_filter, levels DB
- Parametres de tuning : lookback_bars, displacement_atr_factor, volume_threshold, htf_enabled, mood parameters
- Timeframes supportes : tous (specifie dans le code via htf_timeframe)