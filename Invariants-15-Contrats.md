# 15 — Invariants des Contrats (E/S)

> Voir aussi : [[State of Truth]] · [[Database Tables Reference]] · [[Coding Conventions]]

---

## 1. Invariant : Contrats explicites

Chaque module doit définir :

- ses inputs (types, formats, contraintes),
- ses outputs (types, formats, garanties),
- les types des champs,
- les formats des structures (JSON, JSONB, scalaires),
- les contraintes (bornes, énumérations, nullabilité).

---

## 2. Invariant : Pas de contrat implicite

Aucun module ne peut :

- déduire un champ absent,
- inférer un comportement non documenté,
- supposer une valeur par défaut non écrite dans le contrat.

L'absence de spécification est traitée comme une contrainte « non garantie ».

---

## 3. Invariant : Contrats immuables

Un contrat ne peut pas changer sans :

- documentation explicite du changement,
- migration des consommateurs aval,
- validation humaine du changement.

---

## 4. Diagramme des contrats

```mermaid
graph TD
    S[Sentinels] -->|contrat sentinel_output| C[Confluence]
    C -->|contrat confluence_score| P[Playbooks]
    P -->|contrat plan_final| D[DecisionEngine]
    D -->|contrat decision_record| G[Guardian]
    G -->|contrat trade_order| E[Execution]
```

---

## 5. Invariant : Contrats stricts

Un module doit :

- refuser un input invalide,
- refuser un input incomplet,
- refuser un input incohérent.

Un input non conforme déclenche un rejet, pas un fallback.

---

## 6. Invariant : Contrats versionnés

Chaque contrat doit avoir :

- une version (`v1.0`, `v1.1`, etc.),
- un changelog,
- une compatibilité ascendante documentée (ou un breaking change explicite).

---

## 7. Invariant : Contrats de sécurité

Les contrats doivent garantir :

- pas de trade sans Stop Loss,
- pas de trade sans Take Profit,
- pas de trade sans direction explicite,
- pas de trade sans validation Guardian.

---

## 8. Invariant : Contrats de structure

Les données structurelles doivent inclure les concepts ICT/SMC :

- BOS / CHoCH,
- FVG,
- displacement,
- sweep,
- breaker,
- liquidity zones.

Un contrat structurel sans au moins un de ces éléments est incomplet.
