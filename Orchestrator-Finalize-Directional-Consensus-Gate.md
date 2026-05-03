# Finalize — Directional Consensus Gate

## Fonctionnalite

Gate de validation préliminaire qui analyse la cohérence directionnelle entre le trade_side, la confluence, la structure et les sentinelles. Il évalue la dominance multi-TF et retourne un paquet de verdict avec des indicateurs de confiance. Invoqué en fin de pipeline pour filtrer les signaux avant exécution.

## Aspects techniques

- Type : gate
- Inputs : core_packet (confluence, sentinels, trade_side)
- Outputs : dict avec passed/hard_reject/confidence_multiplier/issues
- Logique principale :
  1. Vérifie trade_side valide
  2. Compare confluence/structure avec trade_side
  3. Évalue dominance multi-TF
  4. Applique pénalités pour conflits
  5. Détermine hard_reject via seuils
- Dependances internes : utils.logger, helpers._safe_float, _dir_norm
- Parametres de tuning :
  - HARD_REJECT_SCORE
  - STRUCT_MIN_CONF_OPPOSE
  - CONFLUENCE_BIAS_MIN_CONF
  - PENALTY_* constants
  - MIN_DOMINANCE_GAP