# 13 — Invariants d'Architecture

> Voir aussi : [[State of Truth]] · [[Architecture Overview]] · [[Architecture Layers]] · [[Folder Structure]]

---

## 1. Invariant : 8 couches strictes

L'architecture WongBot est composée de 8 couches immuables :

| Couche | Nom | Rôle |
|---|---|---|
| **L0** | System Control | Boucle maître, pré-checks, filtres session |
| **L1** | Sentinels | Détection des phénomènes de marché |
| **L1.5** | Market Structure | BOS/CHoCH, indicateurs structurels |
| **L2** | Orchestration | Coordination de phases, finalize |
| **L3** | Decision Logic | DecisionEngine, ConfidenceEngine, playbooks |
| **L4** | Validation (Guardian) | Gates contextuels et finaux |
| **L5** | Execution | Connecteurs broker, EES |
| **L6** | Cognitive / Feedback | MetaCluster, Neural, Psychiatric |
| **L7** | Persistence | PostgreSQL, source of truth |

---

## 2. Invariant : Séparation stricte des responsabilités

Chaque couche :

- a un rôle unique,
- ne peut pas empiéter sur une autre,
- ne peut pas modifier une autre.

---

## 3. Diagramme d'architecture

```mermaid
graph TB
    L0[L0 System Control]
    L1[L1 Sentinels]
    L15[L1.5 Market Structure]
    L2[L2 Orchestration]
    L3[L3 Decision Logic]
    L4[L4 Guardian]
    L5[L5 Execution]
    L6[L6 Cognitive]
    L7[L7 Persistence]

    L0 --> L1 --> L15 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

---

## 4. Invariant : Pas de cross-layer

Un module ne peut pas :

- sauter une couche,
- appeler une couche supérieure,
- modifier l'état d'une couche inférieure en aval de son traitement.

Le flux est unidirectionnel L0 → L7 par cycle.

---

## 5. Invariant : Pas de logique dans les orchestrateurs

Les orchestrateurs :

- orchestrent (séquence, parallélisation, timing),
- ne décident pas,
- ne modifient pas les signaux,
- ne modifient pas la structure.

---

## 6. Invariant : Pas de logique dans les connecteurs

Les connecteurs broker :

- exécutent les ordres,
- ne décident pas,
- ne modifient pas les SL/TP,
- ne modifient pas la direction.

Si le broker rejette un ordre, le rejet est journalisé fail-closed.

---

## 7. Invariant : Pas de logique dans la persistence

La couche de persistence :

- enregistre,
- ne modifie pas la donnée,
- ne corrige pas,
- ne filtre pas.

Si une écriture échoue, c'est l'écriture qui échoue — pas la donnée qui est altérée pour passer.
