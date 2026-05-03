# Cyclefloworchestrator

## Fonctionnalite
Orchestrator de cycle de decision pour synchroniser les signaux, confluence, playbooks et gates. Gere la transition entre phases de trade (entry, exit, breakeven) en respectant la logique de surf la vague. Invoque via les playbooks de trade et les modules de gate.

## Aspects techniques
- Type : orchestrator
- Inputs : signals, confluence data, playbook config, broker state
- Outputs : decision_id, gate_result, confidence score
- Logique principale : 1) Valide confluence 2) Execute playbooks 3) Met a jour gates 4) Communique decision
- Dependances : sentinels, playbooks, gates, executor
- Parametres de tuning : _DEFAULT_PARAMS['strict_mode'], PARAMS_TUNE['confidence_threshold'], MAX_RETRIES, TIMEOUT_S