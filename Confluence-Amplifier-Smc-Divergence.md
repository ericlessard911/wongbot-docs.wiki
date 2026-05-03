# Amplifier — Smc Divergence

## Fonctionnalite

L'amplificateur SMC Divergence traite les signaux de divergence pour amplifier la direction de trade existante. Il est positionné dans la couche confluence comme module de validation contextuelle, transformant les signaux bruts en deltas structurés. Ce module est invoqué par confluence_engine pour enrichir les décisions, par playbook_engine pour les stratégies de trade, et peut fonctionner en standalone pour analyser des sentinels isolés.

## Aspects techniques

- Type de module : amplifier
- Inputs : signal_results, context dict, batch de sentinels (format direct/nested/legacy)
- Outputs : score structuré, delta (0-0.38), reason_code, confidence_source, phase, zone_label, details (métriques, tags, bonus)
- Logique principale :
  1. Vérification des types et formats des données
  2. Application des gates durcis (min_scores)
  3. Calcul du delta de base selon la phase (accumulation/structure/trap)
  4. Ajout de bonus pour location/liquidity/displacement
  5. Multiplicateur de confiance basé sur la confiance brute
  6. Clamp final au MAX_TOTAL_DELTA
- Dependances internes : helpers de normalisation, extraction de métriques, validation de zones
- Parametres de tuning :
  - MIN_CONFIDENCE_APPLY (0.60)
  - MIN_STRUCTURE_SCORE (0.50)
  - MIN_LOCATION_SCORE (0.50)
  - MIN_LIQUIDITY_SCORE (0.45)
  - MIN_DISPLACEMENT_SCORE (0.45)
  - BASE_STRUCTURE_DELTA (0.12)
  - ACCUMULATION_DELTA (0.15)
  - TRAP_DELTA (0.24)
  - MAX_TOTAL_DELTA (0.38)