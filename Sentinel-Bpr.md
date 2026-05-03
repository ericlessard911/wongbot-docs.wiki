# Bpr

## Fonctionnalite

Le sentinel BPR detecte les zones de prix equilibrees (BPR) ouverte par une superposition d'un FVG bullish et d'un FVG bearish dans la meme plage de prix. C'est un signal de liquidity contextuel (phase "LIQUIDITY") caracterise par une accumulation d'imbalances institutionnelles dans une zone bidirectionnelle. Le declencheur est une superposition d'au moins 50% (par defaut) entre les FVGs, avec un age gap <= 30 bougies. La direction est neutral par defaut, mais peut heriter du bias HTF si clair (v1.1).

## Aspects techniques

- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), meta keys
- Logique principale : detection de FVGs -> filtrage par lookback -> calcul de superposition -> scoring avec boost de fraicheur/HTF
- Dependances internes : structure.fvg.detect_fvg, mood_manager, htf_bias_manager
- Parametres de tuning : lookback_bars, min_overlap_pct, max_age_gap_bars, htf_enabled, mood_enabled
- Timeframes supportes : tous (filter explicite dans le code)