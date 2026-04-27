# 03 — Invariants de Sécurité

> Voir aussi : [[State of Truth]] · [[Guardian Gates Overview]] · [[Risk Management ULTRA SAFE]]

---

## 1. Invariant : Fail-Closed

En cas d'erreur :

- le bot ne trade pas,
- le bot ne force pas une décision,
- le bot ne prend pas de risque.

L'absence de donnée valide est traitée comme un rejet, jamais comme un passage par défaut.

---

## 2. Invariant : Guardian &gt; Playbooks

Le Guardian a autorité absolue sur :

- les décisions,
- les entrées,
- les sorties.

Aucun playbook ne peut bypasser un gate.

---

## 3. Invariant : Pas d'exécution sans validation

Aucun trade ne peut être exécuté sans :

- validation Guardian,
- validation `ExecutionEligibilityEngine`,
- validation cost-drag.

---

## 4. Invariant : Pas de propagation d'erreur

Une erreur dans :

- un sentinel,
- une structure,
- une confluence

ne doit jamais :

- corrompre un trade,
- corrompre un SL/TP,
- corrompre une décision.

L'erreur est isolée, journalisée, et la chaîne décisionnelle s'arrête fail-closed.

---

## 5. Diagramme de sécurité

```mermaid
graph TD
    P[Playbook Decision] --> G[Guardian Gates]
    G -->|valid| E[Execution Engine]
    G -->|reject| X[No Trade]
```

---

## 6. Invariant : Pas de trade hors session

Les filtres de session sont obligatoires :

- `forex_session_filter`,
- crypto session rules,
- maintenance windows,
- Friday Close Guard.

---

## 7. Invariant : SL/TP obligatoires

Aucun trade sans :

- Stop Loss,
- Take Profit,
- validation cost-drag,
- validation volatility regime.

---

## 8. Invariant : Pas de position orpheline

`TradeShadow` garantit :

- la fermeture des positions invalides,
- la surveillance continue,
- la détection des drifts SL/TP.
