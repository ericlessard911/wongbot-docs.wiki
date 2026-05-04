# Weighting Adapter

## Fonctionnalité

Ce sentinel adapte la confiance brute d'un signal en fonction de l'âge structurel des bougies. Il opère dans la phase de Structure (Structure/Liquidity/Accum/Trap/Expansion) en pondérant la validité du signal selon l'âge des structures identifiées. Les conditions de direction sont déterminées par le poids attribué à l'âge des structures : bullish si le poids est >0.7, bearish si <0.3, neutral sinon.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : symbol, timeframe, raw_confidence, weighting_helper, logger_obj
- Outputs : direction (bullish/bearish/neutral), confidence (0-1), metadata (tier, age, multiplier)
- Logique principale : 
  1. Récupère le helper de pondération
  2. Applique la pondération sur la confiance brute
  3. Ajoute metadata de structure âgée
- Dependances internes : structure_age_weighting_singleton, utils.logger
- Parametres de tuning : non spécifiés dans le code
- Timeframes supportés : explicitement filter dans le code (ex: '1h')