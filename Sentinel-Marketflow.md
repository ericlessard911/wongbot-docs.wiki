# Marketflow

## Fonctionnalite
Le sentinel Marketflow détecte la dynamique macro-structurelle du marché en fusionnant l'analyse cyclique, la liquidité et les structures de prix (BOS, MSS, tendance). Il identifie les phases ICT (expansion, liquidation, accumulation) et émet des signaux directionnels (bullish/bearish) basés sur un score fusionné. Les conditions de déclenchement sont :
- bullish : score > 0.55 et alignement cyclique/liquide
- bearish : score < 0.45 et divergence structurelle
- neutral : score dans la zone neutre avec vote majoritaire des sous-systèmes

## Aspects techniques
- Type : structurel + directionnel
- Inputs : candles, levels DB, htf_bias, sentinels secondaires
- Outputs : {'direction': 'bullish/bearish/neutral', 'confidence': 0-1, 'tags': [...]}
- Logique : fusion des scores cyclique (45%) + liquidité (45%) + structure (10%), avec correction de convergence et gardien
- Dependances : CycleFlowEngine, LiquidityFlowEngine, market_filter
- Paramètres : cycle_weight, direction_bullish_threshold, guardian_trust_floor
- Timeframes : supportés via le paramètre timeframe