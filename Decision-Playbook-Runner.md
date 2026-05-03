# Playbook Runner

## Fonctionnalite
Le module Playbook Runner execute des strategies de trading definies dans la base de donnees (playbooks_v11) en utilisant l'engine PlaybookEngineV11. Il charge les parametres specifiques au symbole et le contexte de marche (candles, BTC metrics) avant d'executer les etapes du playbook. Ce module est invoque via la CLI pour tester les playbooks en mode declaratif.

## Aspects techniques
- Type de module : Orchestrator
- Inputs : nom du playbook, symbole, timeframe
- Outputs : resultat de l'execution du playbook (JSON)
- Logique principale :
  1. Charger le playbook depuis la base de donnees
  2. Recuperer les parametres specifiques au symbole
  3. Charger le contexte de marche (candles, BTC metrics)
  4. Executer le playbook via PlaybookEngineV11
- Dependances internes : DeclarativePlaybookLoaderV11, PlaybookEngineV11, get_router()
- Parametres de tuning : params_default (dans playbooks_v11), strategy_type, enabled, steps