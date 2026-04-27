# Database — Schéma

> **Schema** : `bot_trading`\
****Driver** : psycopg2 2.9.10 · **ORM** : SQLAlchemy 2.0.43 (`pool_pre_ping=True`)\
****Version** : PostgreSQL 17.6 · **Tables** : 80+ actives · **Taille** : \~3.5 GB\
> Voir aussi : [[Database Tables Reference]] · [[GEM Diagnostic Queries]] · [[Invariants 04 Donnees]]

---

## Configuration du pool

```python
pool_size = 10
max_overflow = 20  # configurable via WEBAPP_DB_POOL_SIZE
```

---

## Conventions de colonnes

CatégorieConventionExemple**Chandeliers**Capitalisé, entre guillemets`"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"`**Symbols**UPPERCASE`BTCUSDT`, `EURUSD`**Statuts trade**UPPERCASE`'CLOSED'`, `'OPEN'`, `'PENDING'`**gate_status**lowercase`'processed'`, `'rejected'`, `'expired'`

---

## Distribution de la taille

```mermaid
pie title Distribution de la taille (top tables)
    "audit_pattern_tracking" : 1423
    "sentinels_tracking" : 1269
    "pattern_tracking" : 151
    "guardian_history" : 145
    "candles" : 123
    "indicators_results" : 68
    "Autres" : 300
```

---

## Flux de données

```mermaid
graph LR
    SENT[Sentinels] -->|status=ok| ST[(sentinels_tracking)]
    SG[SignalGenerator] --> SIG[(signals)]
    DB[DecisionBuilder] --> DEC[(decisions)]
    DEB[ExecutorBridge] --> TR[(trades)]
    GC[GuardianController] --> GS[(guardian_state)]
    NNM[NeuralNetworkManager] --> MT[(module_tuning)]
    CC[CognitiveCore] --> CS[(cognitive_state)]
    OL[Ollama Sentinel] --> PS[(psy_snapshots)]
    OL --> SY[(system_state)]
```

---

## Catégories de tables

CatégorieExemples**Données de marché**`candles`, `order_blocks`, `fvg_zones`, `liquidity_sweeps`, `liquidity_pockets`, `market_metrics`**Pipeline**`sentinels_tracking`, `signals`, `decisions`, `trades`, `gate_rejections`**Cognitive**`module_tuning`, `cognitive_state`, `cognitive_history`, `guardian_state`, `guardian_history`**Monitoring (Wong Brain)**`psy_snapshots`, `latency_snapshots`, `system_state`, `hypotheses`**Collaboration IA**`gem_findings`, `ai_tasks`, `chgpt_log`, `ai_roles`

> Détail des colonnes par table : [[Database Tables Reference]].

---

## Règles d'accès

- Préfixer toujours les tables : `bot_trading.decisions`, jamais `decisions`.
- Pas de `SELECT *` en production.
- Paramètres préparés (`%s` ou `:param`), jamais f-strings sur input non contrôlé.
- `raw_decision` est un `text` — caster en `::jsonb` avant `->`/`#>`.

---

## Invariants respectés

- [[Invariants 04 Donnees]] §1 — PostgreSQL = source unique.
- [[Invariants 04 Donnees]] §4 — schéma stable, migrations versionnées.
- [[Invariants 13 Architecture]] §7 — la persistence n'altère jamais les données.
