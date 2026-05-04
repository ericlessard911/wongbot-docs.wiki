# Distribution

## Fonctionnalite

Le sentinel Distribution détecte les zones de distribution où les vendeurs institutionnels offlagent leurs positions avant une baisse majeure du prix. Il identifie les résistances basées sur les swing highs, vérifie si le prix est proche de ces niveaux, et confirme via le volume et la divergence RSI. Ce signal est associé à la phase **Distribution** (ICT) et déclenche un signal **bearish** lorsque le prix est à la résistance avec faible volume, faible RSI, et alignement avec le bias HTF.

Conditions de déclenchement :
- **Bearish** : prix à la résistance (1% strict + 3% étendu), divergence RSI multi-barres, volume > 1.3x moyen, bias HTF bearish.
- **Neutral** : prix ne correspond pas aux critères de résistance ou de volume.

## Aspects techniques

- **Type** : directionnel
- **Inputs** : candles, levels DB, htf_bias, autres sentinels
- **Outputs** : direction='bearish', confiance [0-1], meta keys (phase, résistance_level, RSI, volume_ratio, htf_bias)
- **Logique principale** : détection de swing high → vérification prix à résistance → divergence RSI → volume → bias HTF → score normalisé (base_score + résistance_proximity_factor * 0.6 + boosts)
- **Dépendances internes** : VolatilityManager, market_filter, sentinels_volatility, sentinels_mood
- **Paramètres de tuning** : lookback_bars, resistance_tolerance (1%), volume_threshold (1.3x), resistance_atr_factor (0.3), base_score_context (0.35)
- **Timeframes supportés** : 4h (HTF) et autres via paramètres