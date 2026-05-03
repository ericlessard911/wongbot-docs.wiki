# Accumulation Context

## Fonctionnalite

Le module AccumulationContext enrichit le contexte de trading en vérifiant si le prix actuel se trouve dans une zone d'accumulation détectée par AccumulationSentinel. Il fournit un boost de confiance contextuel pour le calcul des scores (via compute_score()), sans influencer le vote de biais (ICT/PO3/Structure). Utilisé par confluence_engine et playbook_engine, il est invoqué en tant que helper pour renforcer le contexte sans participer au consensus de biais.

## Aspects techniques

- Type de module : context-builder
- Inputs : symbol, lookback_hours, tolerance_ratio, verbosity, current_price, context_multitf_confidence
- Outputs : dict(in_zone, confidence_boost, reason_codes, debug, tags)
- Logique principale : 
  1. Charge les zones d'accumulation depuis la DB
  2. Calcule la proximité prix/niveau de support
  3. Applique un boost de confiance adaptatif (jusqu'à 0.10)
  4. Gère l'anti-double-comptage selon context_multitf_confidence
- Dependances internes : confluence.confluence_models.HelperResult, utils.logger, utils.db_engine
- Parametres de tuning : 
  - lookback_hours (horizon de recherche en heures)
  - tolerance_ratio (tolérance en ratio, non en %)
  - verbosity (niveau de log)
