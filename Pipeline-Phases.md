# Pipeline — Phases en détail

> Voir aussi : [[Pipeline Overview]] · [[Orchestrator Finalize]] · [[DecisionEngine V8]]

---

## Phase 0 — Pre-checks

**Modules** : `manager/PreCheckEngine.py`, `decision/forex_session_filter.py`

VérificationAction si KO`safe_mode == True` (stress, news, volatility)Skip cycleSession forex/crypto ferméeSkip symbols concernésHeartbeat broker staleBlock trades sur ce brokerMaintenance window activeSkip cycleFriday Close Guard (forex)LTF only ou skip selon l'heure

## Phase 1 — Sentinels

**Modules** : `manager/sentinels_orchestrator.py`, `sentinels/sentinel_orchestrator.py`, `sentinels/*.py`

- Lance les 33+ sentinels en parallèle pour chaque (symbol, timeframe).
- Charge les chandeliers via `data_loader`.
- Chaque sentinel produit `(direction, score, confidence, metadata)`.
- Persistance : seuls les `status='ok'` sont écrits dans `sentinels_tracking`.

## Phase 2 — Market Structure

**Modules** : `structure/market_structure.py`, `indicators/indicator_engine.py`

- Détection BOS / CHoCH par symbol/TF.
- Calcul des indicateurs centralisés (ATR, EMA, RSI, ADX, etc.).
- Identification des swings, OBs, FVGs, sweeps actifs.

## Phase 3 — Confluence

**Modules** : `confluence/*.py`, `decision/confluence_engine.py`

- Agrégation multi-source des signaux directionnels.
- Évaluation du régime de marché (TREND / RANGE / TRANSITION).
- Calcul du `confluence_score` (0.0–1.0) + label de biais.
- Production d'un contexte structurel cohérent pour les playbooks.

## Phase 4 — Playbooks

**Modules** : `playbooks/playbook_engine.py`, `playbooks/*.py`, `decision/playbook_runner.py`

- Évaluation parallèle des playbooks candidats.
- Chaque playbook reçoit le contexte complet (sentinels, structure, confluence, bias).
- Arbitrage T3++ : sélection du meilleur candidat selon priorité, cohérence, score.
- Sortie : `plan_final` avec entry / SL / TP.

## Phase 5 — Guardian

**Modules** : `orchestrator/orchestrator_finalize.py`, `orchestrator/finalize/*.py`, `guardian/guardian_ruleset.py`

- 18 gates séquentiels appliqués au candidat.
- Guardian 3-phase : PRECHECK → PROPOSAL (impacts QUALITY/RISK) → FINAL (veto).
- `ConfidenceEngine.apply()` est appelé exactement une fois (Single Application Point).
- Première rejection décisive : court-circuit du reste du pipeline.

> Détail des gates : [[Orchestrator Finalize]] · [[Guardian Gates Overview]] · [[Context Gates]] · [[Guardian Final Gate]].

## Phase 6 — Execution

**Modules** : `decision/decision_executor_bridge.py`, `execution/execution_eligibility_engine.py`, connecteurs broker

- Re-vérification des conditions de marché en temps réel (spread, prix actuel).
- Scoring `EES` (Execution Eligibility) — kill switch slippage / RR.
- Routage broker selon la politique (`routing/*.py`).
- Envoi de l'ordre, capture de la réponse, mise à jour de `trades`.

## Phase 7 — Persistence

**Modules** : `orchestrator/finalize/persistence_with_trace.py`, `decision/signal_generator.py`

- Insertion finale de la décision dans `decisions` (avec `raw_decision` JSONB).
- Population des tables auxiliaires (`signals`, `gate_rejections`, `guardian_history`).
- Aucune modification rétroactive des données amont.

## Phase 8 — Cognitive / Feedback

**Modules** : `manager/meta_cluster.py`, `manager/neural_network_manager.py`, `manager/cognitive_core.py`, `manager/trade_shadow.py`, `psychiatry/psychiatric_core.py`

- `MetaCluster` : analyse des clusters de trades récents.
- `NeuralNetworkManager` : ajustement des poids dans `module_tuning`.
- `CognitiveCore` : ajustement des priorités dans `cognitive_state`.
- `TradeShadow` : surveillance des positions ouvertes (drift SL, stale).
- `PsychiatricCore` : audit santé des modules (asynchrone).

> Détails : [[Cognitive Feedback Loop]].

---

## Garanties transverses

- **Déterminisme** : à inputs identiques, outputs identiques (cf. [[Invariants 01 Structurels]] §9).
- **Fail-closed** : toute erreur dans une phase stoppe le cycle (cf. [[Invariants 03 Securite]] §1).
- **Trace complète** : chaque phase persiste sa contribution avant de céder le contrôle.
- **Pas de cross-layer** : aucune phase n'écrit dans les structures d'une phase amont (cf. [[Invariants 13 Architecture]] §4).
