# Derivatives Bridge

## Fonctionnalite

Ce module integre le contexte des produits derivees (futures, options) dans le moteur de confluence. Il ajuste les scores de confiance en fonction des signaux de positionnement (crowding, squeeze, liquidation) et des caracteristiques du marché (funding rate, open interest). Il sert de pont entre les signaux sentinels et les playbooks, et peut etre invoque en standalone pour des tests. Il participe au traitement des donnees dans la chaine confluence (input -> traitement -> output) en enrichissant les decisions avec des contextes derivees.

## Aspects techniques

- Type de module : bridge
- Inputs : signal_results, context dict, sentinel batch
- Outputs : score modifie, list de codes de raison (POSITIONING_CONFLICT, LIQUIDATION_CONFIRMS, etc.)
- Logique principale : 
  1. Cache des contextes derivees (TTL=30s, taille max=1000)
  2. Charge le contexte a partir des candles (open_interest, funding_rate, Close)
  3. Detecte les conflits de positionnement (crowding, squeeze) et calcule des modifiers
  4. Applique les modifiers aux scores de confiance (clipping entre 0 et 1)
- Dependances internes : sentinels.derivatives_context
- Parametres de tuning : 
  - _DERIV_CTX_TTL (30s)
  - _MAX_CACHE_SIZE (1000)
  - _DEFAULT_PARAMS dans le fichier