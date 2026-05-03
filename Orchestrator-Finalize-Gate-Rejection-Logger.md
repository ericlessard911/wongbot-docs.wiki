# Finalize — Gate Rejection Logger

## Fonctionnalite
Ce module enregistre les rejets de gates dans la table gate_rejections pour analyse post-mortem. Il est invoqué par guardian_final.py et context_gates.py lorsqu'un signal est invalidé. Les rejets alimentent le bridge de learning pour ajuster les poids des modules via guardian_recommendations.

## Aspects techniques
- Type de module : orchestrator
- Inputs : engine (SQLAlchemy), core_packet (détails de trade), reason_code, confidences, compression, flags
- Outputs : insertion dans gate_rejections, queue de recommandations via guardian_recommendations
- Logique principale : 
  1. Insère le rejet dans la base
  2. Calcule et enfile une recommandation de tuning si le changement de poids > 0.5%
  3. Loggue l'événement avec niveau DEBUG
- Dependances internes : sqlalchemy, utils.logger
- Parametres de tuning : 
  - _GATE_TUNING_MAP (mapping reason_code -> (module, type, factor, severity, confidence))
  - _DEFAULT_PARAMS (non spécifié dans le code)
  - params.get() (non spécifié dans le code)
  - variables MAJUSCULES : _GATE_TUNING_MAP