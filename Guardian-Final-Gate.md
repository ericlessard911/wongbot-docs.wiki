# Guardian Final Gate — Seuil de confiance

> **Source** : `orchestrator/finalize/guardian_final.py`\
> Voir aussi : [[Guardian Gates Overview]] · [[Context Gates]] · [[ConfidenceEngine]]

---

## Séquence de décision (premier match gagne)

ConditionActionCode`confidence_after_cost < 0.20`**REJECT**`NO_EDGE_AFTER_COST` (HARD)`confidence_raw < 0.25`**REJECT**`CONFIDENCE_TOO_LOW` (défensif)`confidence_raw < 0.40`**HOLD**`CONFIDENCE_BORDERLINE` (zone coin-flip)sinon**TAKE**`APPROVED`

---

## Pourquoi 0.20 et pas 0.40 ?

Le seuil historiquement documenté de 0.40 est **mathématiquement incompatible** avec les scalps crypto 5m où `cost_drag ~0.70` impose `confidence_raw ≥ 1.33` (impossible — plafond `ConfidenceEngine` = 0.95).

Le seuil **0.20** capture les désastres (par exemple `confidence_after = 0.166`) tout en autorisant les scalps légitimes (`raw 0.70 × 0.30 = 0.21`).

L'EV positif est garanti en amont par `rr_net_minimum` dans `cost_drag.py` — le seuil 0.20 ici est un garde-fou « plus aucun edge », pas une double validation EV.

---

## Cascade pour `confidence_after_cost`

`guardian_final` lit `confidence_after_cost` selon cette cascade de fallbacks :

1. `core_packet["confidence_after_cost_drag"]` (écrit par `cost_drag.py`).
2. `core_packet["cost_drag_result"].confidence_after_cost` (attribut).
3. `core_packet["cost_drag_result"]["confidence_after_cost"]` (dict).
4. Fallback : `confidence_raw` (fail-open si cost_drag non calculé — uniquement pour ne pas rejeter à tort).

---

## Sortie

VerdictConséquence`APPROVED`Le candidat passe au gate suivant (Cost Drag). Si tous les gates aval passent, le trade est exécuté.`HOLD`Pas de trade pris, mais la décision n'est pas marquée définitivement rejetée — utile pour les retries dans la même fenêtre.`REJECT`Décision finalisée avec `take_trade = FALSE` et `reason_code` explicite.

---

## Invariants respectés

- [[Invariants 06 Confiance]] §3 — confiance après coût obligatoire.
- [[Invariants 09 Guardian]] §6 — pas de gate permissif.
- [[Invariants 09 Guardian]] §3 — pas de décision implicite.
