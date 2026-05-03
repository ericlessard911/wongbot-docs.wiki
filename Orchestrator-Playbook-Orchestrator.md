# Playbook Orchestrator

## Fonctionnalite
Le module orchestre la selection du playbook optimal en combinant un gate de viabilite minimale et un selecteur de meilleur playbook. Il reçoit des données de signal, de confluence et de playbook, execute des verifications de base, puis choisit le playbook avec la meilleure score. Ce processus assure une traçabilité et une defensibilité des decisions.

## Aspects techniques
- Type de module: orchestrator
- Inputs: core_packet, signal_data, confluence_data, playbook_data, engine, symbol, timeframe
- Outputs: selected_playbook, match_score, score_map_top3, reason_code, gates_passed, prefilter_rejection, all_scores
- Logique principale:
  1. Verification par le prefilter (gate de viabilite)
  2. Selection du meilleur playbook via scoring
  3. Verification de distorsion temporelle (si playbook selectionne)
  4. Verification de coherence de direction (bias vs playbook)
- Dependances internes: playbook_prefilter, playbook_selector, utils.logger, config.market_types
- Parametres de tuning: _DEFAULT_PARAMS (non specifie), params.get() (non specifie), variables MAJUSCULES (non specifie)