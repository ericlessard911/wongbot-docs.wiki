# Compression Bridge

## Fonctionnalité

Le sentinel Compression Bridge détecte les zones de compression/fakeout en intégrant des données de trois niveaux (Tier 1: SweepSentinel, Tier 2: SMC zones, Tier 3: indicateurs). Il opère en phase d'EXPANSION ou ACCUMULATION en agissant comme un wrapper contextuel. La direction bullish/bearish est déclenchée lorsque les zones de compression sont validées par au moins deux tiers actifs (Sweep + SMC, SMC + Momentum, ou Sweep + Momentum). Le neutral est retourné si aucun tiers n'est actif ou si les données sont incomplètes.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, sentinels tier1/tier2/tier3
- Outputs : direction (bullish/bearish/neutral), confidence [0-1], meta keys (role, timestamp, metrics)
- Logique principale : collecte des données tiers → appel CompressionSentinel → enrichissement avec metadata (tiers actifs, raison de détection)
- Dépendances : SweepSentinel, levels DB, market_filter
- Paramètres de tuning : _DEFAULT_PARAMS (tiers actifs, confiance base), params.get() (tiers spécifiques)
- Timeframes supportés : via le paramètre timeframe du constructeur
