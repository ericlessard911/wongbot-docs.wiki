# ConfidenceEngine — Modèle logit

> **Fichier** : `decision/confidence_engine.py`\
****Appliqué à** : Gate#13 dans `orchestrator_finalize.py` (Single Application Point)\
> Voir aussi : [[Confidence 3 Pillars]] · [[Orchestrator Finalize]] · [[Guardian Final Gate]] · [[Invariants 06 Confiance]]

---

## Formule centrale

```
logit(p_final) = logit(p_base) + Σ clamp_par_categorie( Σ impacts_logit )
```

## Propriétés clés

- Tous les modules **déclarent** des impacts ; le moteur les applique **une seule fois**.
- Additif dans l'espace logit (équivalent multiplicatif dans l'espace probabilité).
- **Budgets par catégorie** — aucune catégorie ne peut dominer.
- **Décroissance temporelle** — les impacts anciens sont moins pondérés (half-life par timeframe).
- Sévérité `HARD_VETO` force la catégorie à son plancher minimum.

---

## Catégories d'impact

CatégorieDescriptionRègles deltas**STRUCTURE**BOS, CHoCH, alignement market structureNormal**RISK**Qualité RR, distance SLNormal**COST**Spread, slippage, cost drag**Deltas positifs interditsMARKET**Régime de volatilité, conditions de liquiditéNormal**SESSION**Session forex, alignement killzoneNormal**QUALITY**Fraîcheur du signal, stale entry**Deltas positifs interditsCOMPLIANCE**Règles broker, limites de positionNormal**OTHER**Impacts diversNormal

> ⚠️ `COST` et `QUALITY` n'acceptent que des deltas **négatifs**. Un delta positif est journalisé comme interdit et clamped à 0.

---

## Calcul de la confiance finale

```
p_final = sigmoid(base_logit + somme_deltas_clamped)
Range : clamped à [0.25, 0.95] (plancher / plafond métier)
```

## Seuils de confiance

SeuilSignification**0.25**Plancher absolu (hard floor du ConfidenceEngine)**0.40**Edge threshold : `confidence_after_cost < 0.40` peut entraîner `NO_EDGE_AFTER_COST`**0.50**Minimum typique pour `take_trade=TRUE`**0.70**Minimum pour exécution (`MIN_CONFIDENCE_EXECUTE`)**0.95**Plafond absolu (hard cap du ConfidenceEngine)

---

## Cost drag

```
cost_drag = cost_total_pips / tp_distance_pips
confidence_after_cost = confidence_raw × (1 − cost_drag)
rr_after_cost = rr_before_cost × (1 − cost_drag)
```

Tiers de cost drag : **GREEN** / **YELLOW** / **RED**.\
La valeur `confidence_after_cost` est la confiance économique réelle utilisée par le Guardian Final Gate.

---

## Single Application Point

`ConfidenceEngine.apply()` est appelé **une seule fois** dans le pipeline, à Gate#13 de `orchestrator_finalize.py`.\
Après cet appel :

- la valeur est stockée dans `core_packet["confidence"]`,
- elle est lue par les gates aval (Guardian Final, kill switches),
- elle est persistée telle quelle dans `decisions.confidence` et `decisions.confidence_after_cost`,
- aucun module aval n'a le droit de la recalculer ou de la transformer.

> Cet invariant est formalisé dans [[Invariants 06 Confiance]] §1.
