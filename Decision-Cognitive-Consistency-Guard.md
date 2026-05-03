# Cognitive Consistency Guard

## Fonctionnalite
Le module CognitiveConsistencyGuard évalue la cohérence d'une thèse de trade en comparant les données provenant du playbook, des sentinels, de la confluence, de la structure de marché et de la phase. Il calcule un score de lucidité et retourne un statut de validation (approved/warn/rejected) pour déterminer si le trade est acceptable. Ce module est invoqué via la fonction evaluate_cognitive_consistency lors de l'analyse d'un packet de données.

## Aspects techniques
- Type de module : gate
- Inputs : packet (dictionnaire contenant symbol, timeframe, direction, confluence, structure, sentinels, etc.)
- Outputs : dictionnaire avec status, gate_status, take_trade, lucidity_score, contradictions, alignments, impacts
- Logique principale : 
  1. Vérification des champs manquants/unknown
  2. Comparaison des directions entre playbook/sentinels/confluence/structure
  3. Calcul de conflits et d'alignements avec pondération selon les règles de configuration
  4. Détection de conflits phase-direction (ex: DISTRIBUTION + LONG sans playbook de reversal)
- Dependances internes : utils.logger, dataclasses, typing
- Parametres de tuning : 
  - min_lucidity_for_approve
  - min_lucidity_for_warn
  - weight_playbook_vs_sentinel
  - weight_phase_vs_direction
  - rr_floor
  - bonus_full_alignment
  - confidence_delta_penalty_threshold