# Ict Bias

## Fonctionnalite

Le module ICT Bias calcule le consensus institutionnel en combinant les indicateurs MA200 (tendance structurelle), RSI14 (momentum) et PO3 (pattern override). Il fournit un score de confiance et des raisons semantiques pour guider la prise de décision. Dans la chaîne confluence, il traite les signaux bruts en contexte pour produire un avis structuré. Appelé par confluence_engine pour enrichir les signaux, par playbook_engine pour les décisions, et en mode standalone pour l'analyse technique.

## Aspects techniques

- Type de module : engine
- Inputs : dataframe candles, contexte PO3, paramètres de verbosity
- Outputs : ModuleResult (bias, confiance, codes raisons, debug)
- Logique principale : 
  1. Calcul MA200 avec pénalité de volume de données
  2. Analyse RSI14 normalisé entre -1 et +1
  3. Gestion du override PO3 avec barrière de confiance
  4. Combinaison pondérée (60% structurel, 30% momentum, 10% pattern)
- Dependances internes : confluence_models, po3_playbook
- Paramètres de tuning : 
  DATA_LIMIT=800
  MIN_CANDLES=600
  ICT_SOFT_CANDLES_PENALTY=0.85
  structural_weight=0.60
  momentum_weight=0.30
  pattern_weight=0.10