# Finalize — Input Validator

## Fonctionnalite
Le module `input_validator` valide les données d'entrée du bot de trading avant exécution. Il évalue la qualité des signaux via des seuils de confiance, applique des pénalités pour des incohérences, et déclenche des rejets durs en cas de violations critiques. Ce module est invoqué par l'orchestrator avant toute décision de trade.

## Aspects techniques
- Type: orchestrator
- Inputs: `core_packet` (confluence, sentinels, trade_side)
- Outputs: dictionnaire avec `passed`, `score`, `hard_reject`, `issues`, `penalties`
- Logique principale:
  1. Extraction des clés prod (confluence, sentinels)
  2. Vérification de la validité de `trade_side`
  3. Calcul de confiance via consensus et votes
  4. Application de pénalités selon les seuils (WEAK_CONSENSUS, dominance, LTF)
  5. Détection de rejets durs via score ou seuils de conflits
- Dependances internes: `_safe_float`, `_dir_norm`, `_infer_bias_confidence`
- Parametres de tuning:
  - `HARD_REJECT_SCORE`
  - `SCORE_MAX`
  - `WEAK_CONSENSUS_AGREEMENT`
  - `PENALTY_TINY`/`PENALTY_MEDIUM`
  - `LTF_STRONG`/`LTF_REBOUND_STRONG`
  - `MITIGATION_FLOOR_THRESHOLD`