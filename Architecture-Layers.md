# Architecture — Couches

> Inventaire fichier-par-fichier des 8 couches de WongBot.\
> Voir aussi : [[Architecture Overview]] · [[Pipeline Phases]] · [[Folder Structure]]

WongBot opère sur **8 couches architecturales**, chacune avec des responsabilités distinctes.

---

## Couche 0 — System Control

FichierRôle`manager/realtime_loop.py`Boucle maître, gestion du cycle`manager/PreCheckEngine.py`Health checks et validations de session`decision/forex_session_filter.py`Filtre des heures de marché Forex

## Couche 1 — Market Sensing (Sentinels)

FichierRôle`manager/sentinels_orchestrator.py`Lance tous les sentinels par batch`sentinels/sentinel_orchestrator.py`Exécuteur par symbol/TF + vote gate`sentinels/*.py`33+ modules sentinels individuels`sentinels/data_loader.py`Chargement des chandeliers pour les sentinels

> Inventaire complet : [[Sentinels Overview]].

## Couche 1.5 — Market Structure

FichierRôle`structure/market_structure.py`Détection BOS/CHoCH par symbol/TF`indicators/indicator_engine.py`Indicateurs techniques centralisés

## Couche 2 — Orchestration

FichierRôle`orchestrator/orchestrator_core_enhanced.py`Orchestrateur événementiel actif`orchestrator/orchestrator_core_legacy.py`Fallback (comportement original)`orchestrator/orchestrator_finalize.py`Pipeline de finalisation à 18 gates

> Détail des gates : [[Orchestrator Finalize]].

## Couche 3 — Decision Logic

FichierRôle`decision/decision_engine.py`Contrôleur principal du pipeline (V8)`decision/confidence_engine.py`Modèle logit unifié de confiance`decision/playbook_runner.py`Exécution des playbooks`playbooks/playbook_engine.py`Moteur d'arbitrage T3++`confluence/*.py`Analyse de confluence (3 piliers)`strategies/*.py`50+ modules de stratégies`strategies/strategy_registry.py`Auto-discovery + couche d'adaptation

## Couche 4 — Validation (Guardian / Gates)

FichierRôle`orchestrator/finalize/`18 modules de gate individuels`guardian/guardian_ruleset.py`Règles 3-phase (PRECHECK / PROPOSAL / FINAL)`decision/guardian_controller.py`Gestionnaire d'état du Guardian`decision/bias_engine.py`Autorité sur le biais HTF`decision/cost_drag_calculator.py`Calcul de l'impact des coûts (spread, slippage)

## Couche 5 — Execution

FichierRôle`decision/decision_executor_bridge.py`Convertisseur Decision → Trade`execution/execution_eligibility_engine.py`Scoring EES`execution/*.py`Connecteurs broker`routing/*.py`Politique de routage broker

## Couche 6 — Cognitive / Feedback

FichierRôle`manager/meta_cluster.py`Cluster de méta-analyse`manager/neural_network_manager.py`Boucle de feedback neural`manager/cognitive_core.py`Système de priorité des stratégies`manager/trade_shadow.py`Surveillance des positions ouvertes / SL-TP`psychiatry/psychiatric_core.py`Audit santé des modules + auto-heal

## Couche 7 — Persistence

FichierRôle`PostgreSQL`Schéma `bot_tradingutils/db_engine.py`Singleton SQLAlchemy`orchestrator/finalize/persistence_with_trace.py`Écriture des décisions avec trace`decision/signal_generator.py`Population de la table `signals`

## Couche transverse — Monitoring / IA

Couche d'observation qui ne participe pas au runtime décisionnel mais qui surveille et analyse le système :

FichierRôle`monitoring/sentinel.py`Scheduler APScheduler des observations`monitoring/checks.yaml`Règles déclaratives de surveillance`monitoring/watchers/psy_state.py`Watcher cognitif état psychologique`monitoring/watchers/latency.py`Watcher latence du cycle`monitoring/reports/morning.py`Brief matinal quotidien`monitoring/analysis/*.py`Analyses on-demand (funnel, autopsy, clusters)`monitoring/ai_ops/*.py`Outils LLM (source reader, code audit, triage)

> Détails : [[Ollama Sentinel]] · [[Wong Brain Analytics]].
