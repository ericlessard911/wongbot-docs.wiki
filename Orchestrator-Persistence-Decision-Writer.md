# Persistence — Decision Writer

## Fonctionnalite
Le module DecisionWriter persiste les décisions finales dans la table bot_trading.decisions. Il assure que gate_reason est toujours non NULL et gère la duplication avant l'insertion. Il est invoqué par le pipeline de trading lors de la finalisation d'une décision.

## Aspects techniques
- Type: Writer
- Inputs: données de décision (dataclass ou dict)
- Outputs: tuple (ok, decision_id)
- Logique principale:
  1. Validation des données de décision (prix, direction)
  2. Vérification des doublons via deduplicator
  3. Résolution de playbook_id via signature
  4. Insertion dans la base de données avec vérification post-commit
- Dependances internes: SQLAlchemy, orchestrator.models, utils.decision_deduplicator
- Parametres de tuning:
  - _DEFAULT_PARAMS (non spécifié)
  - params.get()
  - VARIABLES MAJUSCULES: COST_RATIO_TIER, PLAYBOOK_SIGNATURE, etc.