# Ollama Sentinel

> **Surveillance cognitive locale du système WongBot.**\
> Fichiers : `monitoring/sentinel.py`, `monitoring/ollama_client.py`, `monitoring/checks.yaml`\
> Voir aussi : [[State of Truth]] · [[Wong Brain Analytics]] · [[AI Collaboration System]] · [[Invariants 11 Collaboration IA]]

---

## Rôle

Ollama Sentinel est un **observateur du système**, distinct du runtime décisionnel.\
Il lit l'état du bot à intervalles réguliers, applique des règles d'alerte, et dispatche les notifications vers plusieurs canaux.

> ⚠️ **Invariant rappelé** : Ollama n'intervient **jamais** dans les décisions du bot. Il observe, alerte, et résume — il ne corrige pas, ne route pas, ne décide pas.\
> Voir [[Invariants 11 Collaboration IA]].

---

## Architecture

```mermaid
graph TD
    subgraph "Sources"
        DB[(PostgreSQL bot_trading)]
        LOG[Fichiers logs]
    end
    subgraph "Ollama Sentinel"
        SCH[APScheduler<br/>monitoring/sentinel.py]
        WCH[Watchers<br/>db_query, dedup, rule_engine]
        YML[checks.yaml<br/>règles déclaratives]
        OL[ollama_client<br/>multi-modèles locaux]
        WB[Wong Brain Watchers<br/>psy_state, latency, etc.]
    end
    subgraph "Dispatch"
        DISC[Discord]
        SHE[Google Sheets]
        CL[chgpt_log]
    end

    DB --> WCH
    LOG --> WCH
    SCH --> WCH
    SCH --> WB
    YML --> WCH
    WCH --> OL
    WB --> OL
    OL --> DISC
    OL --> SHE
    OL --> CL
```

---

## Composants

### `monitoring/sentinel.py` — Scheduler maître

Construit le planificateur APScheduler à partir de :

- `checks.yaml` (règles d'observation),
- les watchers Wong Brain (analytique cognitive),
- les jobs périodiques transverses (heartbeat, rapport quotidien, morning brief).

Chaque job exécute soit une requête SQL + règle, soit un watcher Python dédié.

### `monitoring/checks.yaml` — Règles déclaratives

Format YAML avec quatre sections par check :

ChampRôle`name`Identifiant unique (utilisé comme `job_id`)`interval_min`Période d'exécution en minutes`description`Description textuelle`query`Requête SQL exécutée à chaque tick`rules`Liste de règles `{ if, gravity, title, action }`

### `monitoring/ollama_client.py` — Client multi-modèle

Trois modèles Ollama locaux selon la tâche :

TâcheModèleUsage`alertllama3:8b`Alertes courtes, classification rapide`reportdeepseek-r1:8b`Rapports rédigés, autopsies, narratives`fallbackgemma3:4b`Plan B si modèle principal indisponible

### `monitoring/dispatch/` — Canaux de notification

Trois canaux par défaut :

- **Discord** — webhook vers le serveur opérateur,
- **Google Sheets** — onglets de synthèse, audit trail,
- **chgpt_log** — flux conversationnel inter-IA (rôle `ollama`).

Le routage par gravité est :

GravitéCanaux**P0**Discord (mention urgente) + chgpt_log + Sheets**P1**Discord + chgpt_log + Sheets**P2**chgpt_log + Sheets**P3**Sheets uniquement

---

## Checks actifs

10 checks définis dans `checks.yaml` (au déploiement courant).

### Surveillance système

CheckPériodeRôle`bot_heartbeat`5 minDétecte un arrêt du `realtime_loopsentinels_stale`60 minSentinels qui n'ont pas émis depuis trop longtemps`chgpt_log_backlog`120 minMessages inter-IA non traités

### Surveillance des trades

CheckPériodeRôle`orphan_positions_shadow`15 minPositions ouvertes côté broker sans correspondance DB`breakeven_partial_skipped`30 minDétection de partial close non exécuté`sl_streak_pathological`60 minSérie anormale de SL consécutifs`tradelocker_writer_dead`240 minConnecteur TradeLocker écrivain inactif

### Surveillance cognitive (Wong Brain)

CheckPériodeRôle`psy_state_abnormal`30 minÉtat psychologique du bot (tilt / blocked / frozen / incoherent)`cycle_latency_drift`15 minDrift de la latence du cycle vs baseline 7j`psy_snapshots_stale`60 minLe watcher cognitif lui-même n'écrit plus

> Les watchers cognitifs (`psy_state`, `latency`, `morning_brief`) sont détaillés dans [[Wong Brain Analytics]].

---

## Format des règles

Chaque règle dans `checks.yaml` suit ce schéma :

```yaml
- name: example_check
  interval_min: 30
  description: "Description du check"
  query: |
    SELECT col1, col2 FROM bot_trading.table
    WHERE timestamp > NOW() - INTERVAL '30 minutes'
  rules:
    - if: "col1 > 100"
      gravity: P1
      title: "Seuil dépassé"
      action: "Action recommandée à l'opérateur"
```

L'expression `if` est évaluée dans un environnement Python restreint où chaque colonne du résultat SQL devient une variable.\
La première règle qui matche déclenche l'alerte (short-circuit).

---

## Tables alimentées par Ollama Sentinel

TableTypeContenu`bot_trading.psy_snapshots`AppendSnapshots de l'état psychologique du bot (toutes les 30 min)`bot_trading.latency_snapshots`AppendSnapshots de la latence du cycle`bot_trading.system_state`UpsertMémoire clé-valeur partagée entre IA (`heartbeat:*`, statuts de phase, etc.)`bot_trading.hypotheses`CRUDHypothèses testables sur le comportement du bot`bot_trading.chgpt_log`AppendMessages avec `role='ollama'` pour les alertes et rapports

> Détails de schéma dans [[Database Tables Reference]].

---

## Cycle de vie d'une alerte

```mermaid
sequenceDiagram
    participant SCH as Scheduler
    participant W as Watcher
    participant DB as PostgreSQL
    participant OL as Ollama Client
    participant D as Discord
    participant CL as chgpt_log

    SCH->>W: tick (interval écoulé)
    W->>DB: SELECT (query du check)
    DB-->>W: rows
    W->>W: applique rules{} séquentiellement
    alt règle matche
        W->>OL: rédige alerte (llama3 ou deepseek-r1)
        OL-->>W: texte alerte
        W->>D: webhook (gravité ≥ P1)
        W->>CL: INSERT role=ollama
    end
```

---

## Démarrage et exploitation

### Service Windows

Ollama Sentinel tourne en service Windows via `nssm` :

```powershell
nssm start OllamaSentinel
nssm restart OllamaSentinel
nssm stop OllamaSentinel
```

### Logs

Les logs sont écrits dans `R:\Crypto\Script\logs\ollama_sentinel.log`.

### Validation locale

```powershell
cd R:\Crypto\Script\bot-trading
python -m monitoring.tests._wong_brain_phase1_validation
```

Doit afficher `VALIDATION OK` avec tous les jobs enregistrés.

---

## Extension : ajouter un check

1. Éditer `monitoring/checks.yaml` et ajouter une entrée avec `name`, `interval_min`, `query`, `rules`.
2. Redémarrer le service (`nssm restart OllamaSentinel`).
3. Vérifier que le job apparaît dans le scheduler via le test de validation.

Pour une logique trop complexe pour YAML, créer un watcher Python dédié dans `monitoring/watchers/` et l'enregistrer dans `sentinel.build_scheduler()`.

---

## Garde-fous

- **Aucune écriture dans le runtime décisionnel** — Ollama Sentinel lit ; il n'écrit que dans les tables qui lui sont dédiées (`psy_snapshots`, `latency_snapshots`, `system_state`, `hypotheses`, `chgpt_log`).
- **Pas d'auto-correction** — toute alerte est un signal vers l'opérateur, pas un déclencheur d'action.
- **Pas de modification de** `module_tuning` — les ajustements de poids restent l'apanage des modules cognitifs natifs.
