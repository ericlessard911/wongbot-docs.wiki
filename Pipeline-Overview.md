# Pipeline — Vue d'ensemble

> Voir aussi : [[Pipeline Phases]] · [[Orchestrator Finalize]] · [[Architecture Overview]]

---

## Cycle de décision

WongBot exécute un **cycle complet** par symbol/timeframe à intervalle régulier (quelques secondes typiquement). Chaque cycle traverse une séquence de phases strictement ordonnée.

```mermaid
graph LR
    P0[Phase 0<br/>Pre-checks] --> P1[Phase 1<br/>Sentinels]
    P1 --> P2[Phase 2<br/>Structure]
    P2 --> P3[Phase 3<br/>Confluence]
    P3 --> P4[Phase 4<br/>Playbooks]
    P4 --> P5[Phase 5<br/>Guardian]
    P5 --> P6[Phase 6<br/>Execution]
    P6 --> P7[Phase 7<br/>Persistence]
    P7 --> P8[Phase 8<br/>Cognitive]
```

---

## Caractéristiques

| Caractéristique | Détail |
|---|---|
| **Ordre** | Strict, non parallélisable inter-phases |
| **Court-circuit** | Le premier rejet est décisif (pas de poursuite) |
| **Idempotence** | Un cycle réexécuté avec mêmes données produit le même résultat |
| **Trace** | Chaque phase écrit un événement dans la décision finale |
| **Fail-closed** | Toute erreur stoppe le cycle sans trade |

---

## Sortie d'un cycle

À la fin d'un cycle, l'une des deux situations :

| Situation | Conséquence |
|---|---|
| `take_trade = TRUE` | Une décision est persistée, un trade est ouvert |
| `take_trade = FALSE` | Une décision avec `reason_code` est persistée, aucun trade |

Dans les deux cas, la décision est tracée dans `bot_trading.decisions` avec son `raw_decision` (JSONB complet du contexte).

---

## Phases en détail

Le détail phase-par-phase se trouve dans [[Pipeline Phases]].\
Le détail des 18 gates de la phase de finalisation : [[Orchestrator Finalize]].
