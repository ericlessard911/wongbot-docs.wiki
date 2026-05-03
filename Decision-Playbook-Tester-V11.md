# Playbook Tester V11

## Fonctionnalite
Module de test unitaire pour les playbooks declaratifs (playbooks_v11). Valide la structure JSON, execute les steps via PlaybookEngineV11, produit un rapport complet (success/failure/warnings). Supporte le test global (--all) ou unitaire (--module) avec parametrage symbol/timeframe.

## Aspects techniques
- Type : Orchestrator
- Inputs : données playbooks, symbol, timeframe
- Outputs : résultats de test (success/failure), erreurs structurelles/exécution
- Logique principale :
  - Fetch playbooks depuis la DB
  - Valide structure JSON (params_default, steps)
  - Exécute playbook via EngineV11
  - Génère rapport récapitulatif
- Dependances : PlaybookEngineV11, SQLAlchemy
- Paramètres de tuning : non specifie