# Core

## Fonctionnalite
Le module orchestrator_core.py est le cerveau central du système de trading, gérant la sélection entre deux modes d'orchestration (enhanced et legacy) selon la configuration. Il orchestre le traitement des signaux de trading, la coordination des modules et la gestion des risques. Ce module est invoqué par les playbooks et les gates pour déclencher des décisions de trading basées sur les signaux analysés.

## Aspects techniques
- Type de module : orchestrator
- Inputs : engine (SQLAlchemy), symbol, timeframe, sentinel_context, market_structure
- Outputs : packet de décision avec flag "orchestrator_mode" (enhanced/legacy)
- Logique principale :
  - Priorise le mode enhanced si activé, avec gestion d'erreur et fallback legacy
  - Charge dynamiquement le module legacy via importlib si nécessaire
  - Fournit des modes forcé (enhanced/legacy) et statut d'orchestration
- Dependances internes : orchestrator_core_enhanced, orchestrator_core_legacy, utils.logger
- Parametres de tuning :
  - ENHANCED_ORCHESTRATOR_ENABLED (via variable d'environnement)
  - force_run (dans force_enhanced_mode)
  - force_run (dans force_legacy_mode)