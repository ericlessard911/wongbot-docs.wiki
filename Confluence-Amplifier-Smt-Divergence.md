# Amplifier — Smt Divergence

## Fonctionnalite

Le module Smt Divergence Amplifier traite les signaux d'indifférence SMT (Sentinel Market Timing) pour amplifier les deltas intermarchés. Il est positionné dans la couche confluence comme un amplificateur qui enrichit les signaux bruts avec des règles de validation, des seuils de confiance et des bonus contextuels. Ce module est invoqué par confluence_engine pour affiner les signaux avant leur traitement par les playbooks, et par playbook_engine pour exécuter des trades via des décisions structurées. Il peut aussi être utilisé en standalone pour analyser des paquets de signaux.

## Aspects techniques

- Type de module : amplifier
- Inputs : signal_results, context dict, sentinel batch, metrics, tags, meta
- Outputs : score, dict, decision augmentée avec delta, reason_code, confidence_source, event_type, phase, peer_symbol, details
- Logique principale : 
  1. Validation des données critiques (confiance, divergence_strength, liquidité, localisation)
  2. Application de seuils dits "hard gates" pour filtrer les faibles signaux
  3. Calcul de base delta selon le type d'événement (pivot, close, sweep)
  4. Ajout de bonus contextuels (position, liquidité, stacked_smt, trap_style)
  5. Échelle de confiance avec multiplicateur selon le type d'événement
  6. Clamp final pour respecter MAX_TOTAL_DELTA
- Dependances internes : modules confluence/sentinels_tracking, confluence/context_builder
- Parametres de tuning :
  - MIN_CONFIDENCE_APPLY
  - MIN_DIVERGENCE_STRENGTH
  - MIN_LOCATION_SCORE
  - MIN_LIQUIDITY_SCORE
  - MIN_TEMPORAL_ALIGNMENT
  - MIN_SECONDARY_CONFIDENCE
  - BASE_PIVOT_DELTA
  - CLOSE_DIVERGENCE_DELTA
  - SWEEP_DIVERGENCE_DELTA
  - LOCATION_BONUS
  - LIQUIDITY_BONUS
  - STACKED_SMT_BONUS
  - HIGH_PAIR_WEIGHT_BONUS
  - TRAP_STYLE_BONUS
  - MAX_TOTAL_DELTA