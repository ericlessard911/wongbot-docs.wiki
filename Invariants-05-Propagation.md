# 05 — Invariants de Propagation

> Voir aussi : [[State of Truth]] · [[Pipeline Phases]] · [[Orchestrator Finalize]]

---

## 1. Invariant : Propagation unidirectionnelle

```mermaid
graph LR
    S[Sentinels] --> C[Confluence]
    C --> P[Playbooks]
    P --> G[Guardian]
    G --> E[Execution]
```

Aucune couche ne peut :

- remonter l'information,
- modifier une couche précédente,
- réécrire un signal.

---

## 2. Invariant : Phase propagation obligatoire

La phase structurelle (Wyckoff / `cyclemaster`) doit être propagée :

```
sentinels → confluence → playbooks → decision engine
```

Aucune étape ne peut la supprimer ou la remplacer par `None`.

---

## 3. Invariant : Breaker propagation obligatoire

Les zones breaker doivent être propagées :

```
structure → confluence → playbooks → SL/TP builder
```

Le contexte aval doit pouvoir lire la même information structurelle que l'amont.

---

## 4. Invariant : Displacement obligatoire pour FVG

Aucun FVG ne peut être validé sans displacement vérifié.\
Le bypass `DISPLACEMENT_MOMENTUM_BYPASS` exige `displacement_sentinel.score ≥ 0.85`.

---

## 5. Invariant : Sweep propagation

Les sweeps de liquidité doivent être :

- détectés par les sentinels,
- propagés dans la confluence,
- intégrés dans les playbooks aval.

---

## 6. Invariant : Pas de propagation partielle

Une donnée structurelle doit être :

- complète,
- cohérente,
- non ambiguë.

Un champ partiel ou incertain doit être traité comme absent (fail-closed).

---

## 7. Invariant : Pas de propagation silencieuse

Toute donnée manquante doit :

- lever un flag explicite,
- être fail-closed,
- empêcher la décision plutôt que de passer en silence.
