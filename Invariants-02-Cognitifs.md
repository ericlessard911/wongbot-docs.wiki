# 02 — Invariants Cognitifs

> Voir aussi : [[State of Truth]] · [[Cognitive Feedback Loop]] · [[Cognitive Map]]

---

## 1. Rôle du feedback cognitif

Le feedback loop ajuste :

- les poids (`module_tuning`),
- les priorités (`cognitive_state`),
- la santé des modules (`therapy_state`).

Il n'ajuste **jamais** :

- la logique structurelle,
- les règles ICT/SMC,
- les playbooks,
- le Guardian.

---

## 2. Invariant : Aucun apprentissage non supervisé

Le système cognitif :

- lit les résultats,
- ajuste les poids,
- ne modifie jamais la logique.

Aucun apprentissage automatique non contrôlé n'est autorisé.

---

## 3. Invariant : Pas d'autorité décisionnelle

Le feedback loop **ne décide pas** :

- d'entrer en position,
- de sortir,
- de valider un trade.

Il influence uniquement :

- la confiance (via `module_tuning.weight`),
- les priorités (via `cognitive_state`),
- la santé des modules (via `therapy_state`).

---

## 4. Diagramme cognitif

```mermaid
graph TD
    T[(Trades)] --> MC[MetaCluster]
    T --> NNM[NeuralNetworkManager]
    MC --> CC[CognitiveCore]
    NNM --> MT[(module_tuning)]
    CC --> MT
    CC --> CS[(cognitive_state)]
```

---

## 5. Invariant : Poids bornés

Les poids :

- ne peuvent pas dépasser les bornes définies,
- ne peuvent pas être négatifs,
- ne peuvent pas être forcés à zéro sans justification structurelle.

---

## 6. Invariant : Thérapie contrôlée

Le `PsychiatricCore` peut :

- désactiver un module,
- le réactiver,
- ajuster sa santé (`health_score`).

Mais il ne peut :

- ni modifier sa logique,
- ni modifier ses règles structurelles.

---

## 7. Invariant : Pas de rétroaction sur les signaux

Le feedback loop ne modifie jamais :

- les sentinels,
- les signaux,
- les structures,
- les BOS/CHoCH,
- les FVG,
- les sweeps.

Il agit uniquement **après** les trades.
