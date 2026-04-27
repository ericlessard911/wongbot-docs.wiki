# 06 — Invariants de Confiance (ConfidenceEngine)

> Voir aussi : [[State of Truth]] · [[ConfidenceEngine]] · [[Confidence 3 Pillars]] · [[Guardian Final Gate]]

---

## 1. Invariant : Application unique (Single Application Point)

La confiance finale est calculée **une seule fois** par le `ConfidenceEngine`.

Aucun module ne peut :

- recalculer une confiance,
- surcharger la valeur finale,
- appliquer une seconde transformation.

---

## 2. Invariant : Logit Model

Le modèle de confiance utilise un **logit model** institutionnel :

- borné,
- monotone,
- non-linéaire,
- calibré.

Aucun module ne peut :

- remplacer le modèle,
- modifier la fonction,
- appliquer un clamp supplémentaire en dehors du moteur.

---

## 3. Invariant : Confiance après coût (`confidence_after_cost`)

La confiance finale doit intégrer :

- le cost-drag,
- le spread,
- la volatilité,
- le slippage estimé.

Aucun trade ne peut être validé sans cette étape.\
La valeur `confidence_after_cost` est la confiance économique réelle, distincte de la confiance pré-coûts.

---

## 4. Invariant : Pas de confiance composite

Aucun module ne peut :

- combiner plusieurs sources de confiance en parallèle,
- créer une « composite confidence »,
- remplacer la valeur logit du moteur.

Toute influence sur la confiance passe par les **impacts déclarés** (`add_impact`) du ConfidenceEngine.

---

## 5. Diagramme de confiance

```mermaid
graph TD
    C0[Confluence Score] --> CE[ConfidenceEngine Logit]
    P[Playbook Confidence] --> CE
    S[Sentinel Score] --> CE
    CE --> CDC[Cost Drag Adjustment]
    CDC --> CF[confidence_after_cost]
```

---

## 6. Invariant : Neutralité

Une confiance faible n'est pas une confiance négative.\
**Neutralité = abstention**, jamais « faible bearish » ou « faible bullish ».

---

## 7. Invariant : Pas de confiance implicite

Aucun module ne peut :

- déduire une confiance,
- inférer une confiance,
- utiliser un score brut comme proxy de confiance.

Seul le `ConfidenceEngine` produit la valeur officielle utilisée par le Guardian.
