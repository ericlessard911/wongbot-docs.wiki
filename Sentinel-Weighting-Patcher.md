# Weighting Patcher

## Fonctionnalite

Ce sentinel applique un poids à la confiance des signaux de 5 sentinels critiques (CycleMasterWrapper, SweepSentinel, AccumulationSentinel, DistributionSentinel, MomentumShiftSentinel) en fonction de l'âge structurel du marché. Il opère en phase Structure/Liquidity/Trap via le calcul de poids basé sur l'âge des bougies et la confiance brute. Les conditions de direction sont déterminées par le helper de poids : bullish si le poids renforce la tendance, bearish si il inverse, neutral si le poids est insuffisant ou indéterminé.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence range [0-1], meta keys (tier, age, multiplier)
- Logique principale : extraction de la confiance brute → application du poids → ajout de metadata (tier, age, reduction_pct)
- Dependances internes : weighting_helper, levels DB tables, market_filter
- Parametres de tuning : non specifie
- Timeframes supportes : filter explicit dans le code