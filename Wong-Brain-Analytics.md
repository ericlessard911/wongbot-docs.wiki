# Wong Brain Analytics

> **Couche analytique cognitive du système WongBot.**\
> Module : `monitoring/` (sous-paquets `analysis/`, `watchers/`, `reports/`, `ai_ops/`)\
> Voir aussi : [[Ollama Sentinel]] · [[Cognitive Feedback Loop]] · [[State of Truth]]

---

## Pourquoi Wong Brain ?

Le runtime WongBot prend des décisions à la cadence des cycles ; il ne s'observe pas lui-même.\
Wong Brain est la couche d'**introspection** : elle lit ce qui s'est passé, calcule des indicateurs cognitifs, détecte des patterns, et produit des résumés exploitables par l'opérateur ou par les autres IA.

> **Wong Brain n'a aucun pouvoir décisionnel.** Il n'écrit que dans les tables dédiées (`psy_snapshots`, `latency_snapshots`, `system_state`, `hypotheses`). Voir [[Invariants 11 Collaboration IA]].

---

## Vue d'ensemble

```mermaid
graph TB
    subgraph "Watchers périodiques"
        PSY[psy_state<br/>30 min]
        LAT[latency_doctor<br/>15 min]
        MOR[morning_brief<br/>07h00 UTC]
        CLU[clusters analysis<br/>on-demand]
    end
    subgraph "Analyses on-demand"
        FUN[funnel<br/>signal→trade]
        ROU[router_sanity]
        AUT[trade_autopsy]
        SEN[sentinel_profile]
        HYP[hypothesis_tracker]
    end
    subgraph "Outils IA"
        SR[source_reader]
        CA[code_audit]
        TR[triage]
    end
    subgraph "Persistance"
        DB[(psy_snapshots<br/>latency_snapshots<br/>system_state<br/>hypotheses)]
    end
    subgraph "Sortie"
        OL[Ollama LLM]
        BR[morning_brief Discord]
        CL[chgpt_log]
    end

    PSY --> DB
    LAT --> DB
    MOR --> OL
    OL --> BR
    OL --> CL
    CLU --> OL
    FUN --> OL
    AUT --> OL
    HYP --> DB
```

---

## Watchers périodiques

### `psy_state` — état psychologique du bot

AttributDétailFichier`monitoring/watchers/psy_state.py`Période30 minPersistance`bot_trading.psy_snapshots`

**Rôle** : classifier l'état du bot sur une fenêtre roulante (60 min) à partir de :

- `cognitive_history` : reward, stress, trust score,
- `decisions` : volume total, take_trade, gate blocks,
- `trades` : streaks SL et TP,
- `market_mood_log` : humeur de marché propagée.

**États possibles** :

ÉtatSignification`balanced`Activité normale, mix équilibré take/block`aggressive`Take_ratio anormalement élevé`defensive`Volume bas, sélectivité forte`blocked`Take_ratio &lt; 5 % (filtre quasi total)`incoherent`Reward ≠ outcomes observés`frozen`Aucune décision sur la fenêtre`euphoric`Streak TP + confidence haute`tilt`Streak SL ≥ 5 + confidence qui dérive

L'état `intensity` ∈ \[-1, 1\] mesure l'éloignement du baseline `balanced`.

### `latency_doctor` — drift du cycle

AttributDétailFichier`monitoring/watchers/latency.py`Période15 minPersistance`bot_trading.latency_snapshots`

**Rôle** : détecter un ralentissement (ou accélération) anormal du cycle décisionnel.

Utilise un proxy basé sur les écarts entre décisions consécutives par `(symbol, timeframe)`. Compare la fenêtre récente (30 min) à un baseline 7 jours. Catégorise :

LabelSignification`normal`Latence cohérente`slowdown_minor`1.5×–2.5× baseline`slowdown_severe`&gt; 2.5× baseline`speedup`&lt; 0.6× baseline`no_baseline`Pas assez d'historique

### `morning_brief` — synthèse matinale

AttributDétailFichier`monitoring/reports/morning.py`Heure07h00 UTC quotidienSortieDiscord + `chgpt_log` + Sheets

**Rôle** : produire un rapport quotidien en français destiné à l'opérateur.

Source des données :

- dernier `psy_snapshot`,
- dernier `latency_snapshot`,
- top clusters de pertes (7 jours),
- backlog `chgpt_log` non lu côté Eric.

La rédaction passe par Ollama (`deepseek-r1:8b`) uniquement pour la section narrative « Action items du matin ». Le reste est composé en pure SQL → markdown.

### Cluster analysis (loss / profit)

AttributDétailFichier`monitoring/analysis/clusters.py`ModeOn-demandSortieJSON / morning brief

**Rôle** : trouver les axes dimensionnels qui dominent les pertes (ou les gains) sur une fenêtre.

Dimensions analysées : `playbook`, `symbol`, `broker`, `session`, `direction`, `volatility_context`, `trade_grade`. Combinaisons multi-dim avec score de dominance.

Flags émis automatiquement :

- `dominant_cluster` (un cluster &gt; 50 % du total),
- `all_same_session` (concentration temporelle),
- `single_broker_dominant`, etc.

---

## Analyses on-demand

### `funnel` — entonnoir signal → trade

`monitoring/analysis/funnel.py`

Décompose la chaîne :

```
sentinels_tracking → processed → decisions → take_trade → trades → tp/sl
```

Calcule les taux de conversion par étape, le top des `reason_code` de rejet, et la performance par sentinel.\
Utile pour comprendre où meurent les signaux dans la chaîne.

### `router_sanity` — santé du playbook router

`monitoring/analysis/router.py`

Audit du router :

- breakdown des `reason_code` de rejet,
- rejets niveau broker (`reason_code_broker`),
- stats par playbook (volume, take_ratio, WR),
- playbooks dormants (enabled mais 0 décision sur la fenêtre).

### `trade_autopsy` — autopsie individuelle

`monitoring/analysis/trade_autopsy.py`

Pour un trade donné, recompose tout le contexte :

- décision originale (avec `raw_decision` JSONB),
- signaux d'entrée (sentinels liés au `decision_id`),
- humeur de marché au moment de l'entrée,
- statut breakeven,
- flags structurels (RR aberrant, shadow desync, etc.),
- narrative de 3–5 phrases via Ollama.

Mode batch : `autopsy_recent(hours=24, only_losses=True)` pour analyser un lot.

### `sentinel_behavior_profiler`

`monitoring/watchers/sentinel_profile.py`

Profile chaque sentinel sur une fenêtre :

- volume,
- taux de processing,
- distribution des statuts,
- confidence moyenne,
- détection d'outliers volume (z-score sur log),
- détection de sentinels muets sur la dernière heure,
- détection de contradictions cross-sentinel sur même symbol+TF.

### `hypothesis_tracker`

`monitoring/analysis/hypothesis.py`

Permet de transformer une observation en **hypothèse testable** :

```
title       : "Si on relâche conditions playbook sur grade B+, combien passeraient ?"
statement   : "Le filtre playbook est trop strict sur les setups grade B+ avec confidence > 0.7"
test_query  : SELECT COUNT(*) ... WHERE reason_code='NO_PLAYBOOK_CANDIDATE' AND confidence > 0.7
threshold   : {"op": "row_count_gt", "value": 50}
```

Le tracker exécute le test périodiquement et incrémente `evidence_for` ou `evidence_against`. L'opérateur résout l'hypothèse en `validated`, `falsified`, `inconclusive`, ou `archived`.

---

## Outils IA (`ai_ops/`)

Outils de support pour les autres IA, pas pour le runtime.

### `source_reader`

Lecture sandboxée de fichiers source du repo (limitée à `BOT_TRADING_ROOT`). Découpage AST pour Python (par fonction/classe), fenêtre de lignes pour les autres formats. Renvoie des blocs prêts pour un contexte LLM (4–8k tokens).

### `code_audit`

Pré-audit local d'un fichier Python via Ollama (catégories : `bug`, `perf`, `security`, `style`, `architecture`, `dead_code`). Filtrable par sévérité. Sert de pré-filtre avant un audit Gemini plus coûteux.

### `triage`

Trie les messages `chgpt_log` non lus en quatre catégories :

- `urgent` — risque capital, action immédiate,
- `decision_eric` — demande d'arbitrage,
- `dev` — tâche technique inter-IA,
- `routine` — info, pas d'action.

Combine LLM (Ollama) et fallback heuristique par mots-clés.

### `system_state` — mémoire clé-valeur

Helpers pour `bot_trading.system_state` :

- `get_state(key)`, `set_state(key, value, namespace)`,
- `list_keys(prefix=...)`,
- `touch_heartbeat(component)`,
- `increment_counter(key)`.

Mémoire partagée entre les IA : `wong_brain_phase1_status`, `last_morning_brief_sent_at`, etc.

---

## Tables Wong Brain

### `psy_snapshots` — append-only

ColonneTypeDescription`id`serialPK`snapshot_at`timestamptzMoment du snapshot`window_minutes`intFenêtre observée`psy_state`textÉtat (cf. tableau plus haut)`intensity`floatIntensité de l'état`decisions_total`intDécisions sur la fenêtre`decisions_take_trade`intTake_trade=TRUE`decisions_blocked`intBloquées par gate`avg_confidence`floatConfidence moyenne`sl_streak`intStreak SL en cours`tp_streak`intStreak TP en cours`avg_reward`floatReward moyen (cognitive_history)`avg_stress`floatStress moyen`trust_score`floatScore de confiance moyen`market_mood`textHumeur de marché propagée`drivers`jsonbTop drivers ayant influencé l'état`raw`jsonbDonnées brutes du snapshot

### `latency_snapshots` — append-only

Stocke `p50/p95/p99_router_ms`, `drift_ratio`, `drift_label`, `slowest_symbols`, comparaison à un baseline 7j.

### `system_state` — upsert clé-valeur

ColonneDescription`key`snake_case, max 200 chars`value`jsonb`namespaceglobal`, `wong_brain`, `reports`, `audits`, `gemini`, `heartbeatsupdated_at`, `updated_by`Audit de l'écriture`description`Description optionnelle

### `hypotheses` — CRUD

Cycle : `pending` → (`validated` | `falsified` | `inconclusive` | `archived`).\
Compteurs `evidence_for` / `evidence_against` mis à jour automatiquement par `run_test`.

> Détails complets dans [[Database Tables Reference]].

---

## Workflow type d'un cycle Wong Brain

```mermaid
sequenceDiagram
    participant SCH as Scheduler
    participant PSY as psy_state watcher
    participant LAT as latency_doctor
    participant MOR as morning_brief
    participant DB as PostgreSQL
    participant OL as Ollama
    participant DI as Discord

    Note over SCH: Toutes les 30 min
    SCH->>PSY: tick
    PSY->>DB: SELECT cognitive_history, decisions, trades
    DB-->>PSY: data
    PSY->>PSY: classifie état
    PSY->>DB: INSERT psy_snapshots

    Note over SCH: Toutes les 15 min
    SCH->>LAT: tick
    LAT->>DB: SELECT decisions (gap analysis)
    DB-->>LAT: data
    LAT->>DB: INSERT latency_snapshots

    Note over SCH: 07h00 UTC
    SCH->>MOR: tick quotidien
    MOR->>DB: SELECT derniers snapshots + clusters + chgpt_log
    DB-->>MOR: data
    MOR->>OL: prompt narrative (deepseek-r1)
    OL-->>MOR: action items
    MOR->>DI: webhook brief
    MOR->>DB: INSERT chgpt_log (role=ollama)
```

---

## Garde-fous

- **Pas d'écriture hors zone Wong Brain** : aucun watcher n'écrit dans `decisions`, `trades`, `module_tuning`, `cognitive_state`.
- **Pas d'autocorrection** : tous les findings sont des signaux. L'opérateur ou un patch revu décide de l'action.
- **Pas de feedback dans le runtime** : les snapshots ne servent pas d'input à un module décisionnel actif. Ils sont consultés post-événement.
- **Audit complet** : chaque décision ou alerte produite par Wong Brain est tracée avec son auteur (`role=ollama`, `module='watcher_xxx'`) dans `chgpt_log`.
