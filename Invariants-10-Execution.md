# 10 — Invariants d'Exécution

> Voir aussi : [[State of Truth]] · [[Broker Connectors]] · [[Risk Management ULTRA SAFE]]

---

## 1. Invariant : Exécution ≠ Décision

L'exécution ne peut pas :

- modifier la décision,
- recalculer un SL/TP,
- ajuster la direction.

La couche d'exécution traduit la décision en ordre broker, sans transformation.

---

## 2. Invariant : Validation obligatoire

Aucun trade ne peut être exécuté sans :

- Guardian validé,
- `confidence_after_cost` validée,
- `ExecutionEligibilityEngine` validé.

---

## 3. Invariant : Pas de trade hors conditions

L'exécution doit vérifier en temps réel :

- le spread,
- la volatilité,
- la disponibilité du broker,
- la cohérence du prix par rapport à la décision.

Tout écart anormal entraîne un rejet (kill switch slippage/RR).

---

## 4. Diagramme d'exécution

```mermaid
graph TD
    D[Decision Validée] --> EEE[ExecutionEligibilityEngine]
    EEE --> BRK[Broker Connector]
    BRK --> TR[(trades)]
    TR --> TS[TradeShadow]
```

---

## 5. Invariant : Pas de position orpheline

`TradeShadow` doit :

- surveiller chaque position ouverte,
- fermer les positions invalides (drift SL, stale),
- détecter les désynchronisations entre la DB et le broker.

---

## 6. Invariant : Pas de modification runtime

L'exécution ne peut pas :

- recalculer un SL,
- recalculer un TP,
- recalculer un entry price.

Les valeurs proviennent de la décision et ne sont pas réajustées par le connecteur.

---

## 7. Invariant : Pas d'effet sur la logique

L'exécution n'influence jamais :

- les sentinels,
- la structure,
- la confluence,
- les playbooks,
- le Guardian.

Son rôle est strictement de transmission et de surveillance.
