# 09 — Invariants du Guardian

> Voir aussi : [[State of Truth]] · [[Guardian Gates Overview]] · [[Context Gates]] · [[Guardian Final Gate]]

---

## 1. Invariant : Autorité absolue

Le Guardian a autorité totale sur :

- l'acceptation d'un trade,
- le rejet d'un trade,
- la validation finale.

Aucun module ne peut bypasser un gate.

---

## 2. Invariant : Gates séquentiels

Les gates doivent être :

- exécutés dans l'ordre défini,
- non contournables,
- non parallélisés.

Le premier rejet est décisif (short-circuit).

---

## 3. Invariant : Pas de décision implicite

Le Guardian ne peut pas :

- inférer une décision favorable en l'absence d'information,
- corriger un playbook,
- ajuster un SL/TP.

Il **valide** ou **rejette** — il ne modifie jamais.

---

## 4. Diagramme du Guardian

```mermaid
graph TD
    P[Playbook Decision] --> G1[Gate 1]
    G1 --> G2[Gate 2]
    G2 --> G3[Gate 3]
    G3 --> Gn[... Gate N]
    Gn -->|valid| OK[Trade Validé]
    Gn -->|reject| RJ[Rejet + reason_code]
```

---

## 5. Invariant : Pas de gate silencieux

Un gate doit :

- produire un verdict explicite (`pass` ou `reject`),
- produire un motif (`reason_code`),
- être traçable dans `decisions.gate_checks`.

---

## 6. Invariant : Pas de gate permissif

Un gate ne peut pas :

- ignorer une condition,
- accepter par défaut,
- accepter en cas d'erreur.

**Fail-closed obligatoire**.

---

## 7. Invariant : Pas de modification structurelle

Le Guardian ne modifie jamais :

- la structure,
- les signaux,
- la confluence,
- les playbooks.

Son rôle est strictement de validation, pas de transformation.
