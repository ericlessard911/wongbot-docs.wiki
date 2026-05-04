# Mitigation

## Fonctionnalite

Le sentinel Mitigation détecte les mitigations des ordres de Smart Money : quand le prix atteint un extrême (high/low) puis recule, indiquant un sweep de liquidité et une mitigation des ordres. Utilisé pour confirmer des stratégies ICT/SMC. Il traque le pourcentage de mitigation et les dynamiques de récupération.

Le sentinel identifie trois phases ICT : Structure (pullback léger), Liquidity (recul modéré), Accum (profonde pullback = accumulation), Expansion (modérée pullback = distribution). Les conditions déclenchant bullish/bearish/neutral dépendent du pourcentage de mitigation et de la phase classifiée (ACCUMULATION/EXPANSION/STRUCTURE).

## Aspects techniques

- Type de sentinel : directionnel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique principale : détection de mitigation -> scoring -> direction (clamping entre norm_min/norm_max, classification en ACCUMULATION/EXPANSION/STRUCTURE)
- Dependances internes : autres sentinels, levels DB tables, market_filter
- Parametres de tuning : recent_lookback, recent_high_threshold, mitigation_normalize_min/max, volume_spike_multiplier, guardian_stress_penalty/lucidity_boost/trust_penalty
- Timeframes supportes : paramétrés via timeframe