# Database — Tables (référence)

> Voir aussi : [[Database Schema]] · [[GEM Diagnostic Queries]] · [[Invariants 04 Donnees]]

---

## Tables centrales

### `candles` — chandeliers (\~123 MB, 25 cols)

- **Colonnes clés** : `symbol`, `timeframe`, `timestamp`, `"Open" / "High" / "Low" / "Close" / "Volume"` + 19 dérivées.
- **Écrites par** : `process_symbol`, `process_forex_symbol`.
- **Lues par** : tous les sentinels, `IndicatorEngine`, `CycleMasterSentinel` HTF load.

### `sentinels_tracking` — observations sentinels (\~1269 MB, 22 cols)

- **Colonnes clés** : `symbol`, `timeframe`, `sentinel`, `status`, `confidence`, `score`, `direction`, `phase`, `data` (JSONB), `created_at`, `cycle_number`, `linked_decision_id` (FK), `processed_by_playbook`, `processed_at`.
- **⚠️ Critique** : seuls les `status='ok'` sont persistés (SKIPPED / ERROR → pas de row).

### `signals` — signaux structurés (\~5 MB, 34 cols)

- **Colonnes clés** : `symbol`, `timeframe`, `direction`, `strategy_name`, `confidence`, `score`, `entry_price`, `stop_loss`, `take_profit`, `signal_type`, `signal_source`, `created_at`, `cycle_number`.
- **Écrite par** : `decision/signal_generator.py`.

### `decisions` — décisions de trade (la table la plus riche, 86 cols)

CatégorieColonnes**Identité**`id`, `symbol`, `timeframe`, `timestamp`, `direction`, `cycle_number`, `decision_hash`**Verdict**`take_trade` (bool), `gate_status`, `gate_reason`, `reason_code`, `gate_checks` (JSONB)**Prix**`entry_price`, `stop_loss`, `take_profit`, `tp2_price`, `sl_be_price`, `rr_ratio`, `rr_before_cost`, `rr_after_cost`**Confidence**`confidence`, `confidence_raw`, `confidence_after_cost`, `cost_drag`**Coût**`cost_total_pips`, `cost_spread_pips`, `cost_commission_pips`, `cost_slippage_est_pips`, `tp_distance_pips`, `sl_distance_pips`, `cost_ratio_tier`, `cost_audit_snapshot` (JSONB)**Sizing**`position_sizing_adjusted_size`, `_base_size`, `_vol_multiplier`, `_vol_regime`, `_risk_pct`**Exécution**`bridge_eligible`, `bridge_processed`, `trades_created_count`, `selected_brokers` (ARRAY), `broker_allocation` (JSONB)**Qualité**`trade_grade` (A/B/C/D), `overall_quality`, `sl_quality_score`**Playbook**`playbook_id`, `playbook_signature`**Brut**`raw_decision` (TEXT, à caster en JSONB), `ees_breakdown` (JSONB)

### `trades` — trades exécutés (57 cols)

- **Colonnes clés** : `id`, `symbol`, `timeframe`, `direction`, `decision_id` (FK), `entry_price`, `sl_price`, `tp_price`, `tp2_price`, `status`, `result_text`, `pnl_usd`, `pnl_pct`, `rr`, `volume`, `confidence`, `execution_mode` (real/paper/virtual), `closed_at`, `breakeven_activated`, `partial_tp_legs_status` (JSONB), `shadow_missing_since`, `playbook_signature`, `entry_mode`, `entry_reason`, `metadata` (JSONB).

---

## Tables marché

TableColsRôle`order_blocks`13`symbol`, `timeframe`, `ob_type`, `ob_high/low`, `mitigated` (bool)`fvg_zones`16`symbol`, `timeframe`, `fvg_type`, `fvg_high/low/midpoint`, `filled` (bool)`liquidity_sweeps`15`symbol`, `timeframe`, `sweep_type`, `sweep_price`, `reversed` (bool)`liquidity_pockets`—EQH/EQL, percentile 85/15, touches ≥ 2, TTL 72h`market_metrics`23Par symbol/cycle : `spread`, `volume`, `volatility`, `ATR`, `OI`, `funding_ratemarket_mood_log`—Humeur de marché propagée par cycle

## Tables Cognitive / Guardian

TableRôle`guardian_statetrust`, `lucidity`, `stress`, `moodguardian_history`Snapshots historiques du Guardian`guardian_validations`Validations par décision`cognitive_state`Lu par `PolicyGateHelper` (NORMAL / REDUCE_RISK / HOLD / EMERGENCY)`cognitive_history`Reward, stress, trust score par cycle`gate_rejections`Logs des rejets par gate

## Table de configuration centrale — `module_tuning`

> Le **système nerveux central** : \~106 paramètres reconfigurables à chaud sans restart.

ColonneRôle`module`Identifiant du module`best_params`JSONB des paramètres optimaux`enabled`, `adaptive`Flags d'activation`weight`, `health_score`, `lucidity_score`, `trust`Métriques de santé / pondération`statusactive` / `disabled` / `observationobservation_mode`bool — mode lecture seule pour test`criticality`, `gold_badge`Niveau de criticité, badge "module éprouvé"`param_by_regime`JSONB — overrides par régime de marché`therapy_state`JSONB — état recovery du `PsychiatricCore`

- **Écrites par** : `neural_network_manager.py`, `psychiatric_core.py`.
- **Lues par** : tous les sentinels (`load_module_params`), `PlaybookEngine`, `ConfluenceEngine`.

---

## Tables Wong Brain (Ollama / monitoring)

### `psy_snapshots` — append-only

ColonneTypeDescription`id`serialPK`snapshot_at`timestamptzMoment du snapshot`window_minutes`intFenêtre observée`psy_state`text`balanced` / `aggressive` / `defensive` / `blocked` / `incoherent` / `frozen` / `euphoric` / `tiltintensity`float\[-1, 1\]`decisions_total`intDécisions sur la fenêtre`decisions_take_trade`int`take_trade=TRUEdecisions_blocked`intBloquées par gate`avg_confidence`floatConfidence moyenne`sl_streak`, `tp_streak`intStreaks en cours`avg_reward`, `avg_stress`, `trust_score`floatMétriques cognitives`market_mood`textHumeur de marché propagée`drivers`jsonbTop drivers`raw`jsonbDonnées brutes

### `latency_snapshots` — append-only

`p50/p95/p99_router_ms`, `drift_ratio`, `drift_label`, `slowest_symbols`, comparaison à un baseline 7j.

### `system_state` — upsert clé-valeur

ColonneDescription`key`snake_case, max 200 chars`value`jsonb`namespaceglobal`, `wong_brain`, `reports`, `audits`, `gemini`, `heartbeatsupdated_at`, `updated_by`Audit`description`Description optionnelle

### `hypotheses` — CRUD

ColonneDescription`id`serial`title`, `statement`Énoncé`test_query`, `test_threshold`SQL + règle d'évaluation`statuspending` / `validated` / `falsified` / `inconclusive` / `archivedevidence_for`, `evidence_against`Compteurs`last_tested_at`, `last_test_result`Trace de la dernière évaluation`created_by`, `resolved_by`, `resolved_at`Audit

> Détails fonctionnels : [[Wong Brain Analytics]].

---

## Tables Collaboration IA

TableRôle`gem_findings`Registre des findings d'audit (bugs, améliorations, régressions)`ai_tasks`File de tâches inter-IA`ai_roles`Référence des capacités des agents`chgpt_log`Communication asynchrone inter-IA (Claude Chat, Claude Code, Gemini, Copilot, Ollama, Eric)

> Convention `chgpt_log.role` : `chat`, `code`, `gemini`, `copilot`, `ollama`, `eric` (+ legacy `user`/`assistant`).
