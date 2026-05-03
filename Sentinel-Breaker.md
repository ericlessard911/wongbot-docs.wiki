# Breaker

## Fonctionnalité

Le Breaker détecte les blocages de rupture ICT (Failed Breaks) - des ruptures échouées qui réversent, signalant des pièges institutionnels. Il identifie des patterns de réversal institutionnels dans le cadre de la méthode SMC/ICT.

Phase ICT : "TRAP" (piège institutionnel)

Conditions de direction :
- Bullish : rupture baissière échouée (support maintenu + réversal)
- Bearish : rupture haussière échouée (résistance maintenu + réversal)
- Neutral : absence de rupture significative ou validation insuffisante

## Aspects techniques

- Type : structurel (détection de patterns de rupture)
- Inputs : candles, niveaux DB, htf_bias, autres sentinels
- Outputs : {'direction': 'bullish/bearish/neutral', 'confidence': 0-1, 'meta_keys': ...}
- Logique principale :
  1. Validation de rupture réelle (rupture + réversal institutionnel)
  2. Contexte ATR (magnitude de la rupture par rapport à la volatilité)
  3. Confirmation de volume (achats/ventes massifs à la rupture)
  4. Confirmation multi-candles (réversal soutenu)
  5. Confirmation HTF (piège institutionnel vs rebond local)
- Dependances internes : sentinels/mood_manager, sentinels/volatility_manager, levels DB
- Paramètres de tuning :
  - lookback_bars (30)
  - min_break_pct (0.20 crypto, 0.10 métaux, 0.05 FX)
  - volume_threshold (1.2 crypto, 1.0 métaux, 0.8 FX)
  - atr_factor (0.5)
  - retest_proximity_pct (5%)
- Timeframes supportés : tous (filtrage explicite dans le code)