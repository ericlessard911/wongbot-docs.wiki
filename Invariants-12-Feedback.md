# 12 — Invariants du Feedback Loop

> Voir aussi : [[State of Truth]] · [[Cognitive Feedback Loop]] · [[Cognitive Map]]

---

## 1. Invariant : Feedback après exécution uniquement

Le feedback loop agit **uniquement après** :

- la décision,
- l'exécution,
- la clôture du trade.

Il ne peut pas influencer un trade en cours.

---

## 2. Invariant : Pas de rétroaction sur la logique

Le feedback loop ne modifie jamais :

- les sentinels,
- la structure,
- la confluence,
- les playbooks,
- le Guardian,
- l'exécution.

---

## 3. Invariant : Ajustements bornés

Les ajustements autorisés :

| Ajustement | Table | Module responsable |
|---|---|---|
| Poids | `module_tuning.weight` | `NeuralNetworkManager` |
| Priorité | `cognitive_state` | `CognitiveCore` |
| Santé | `module_tuning.therapy_state` | `PsychiatricCore` |

Les ajustements interdits :

- direction d'un trade,
- SL/TP,
- structure,
- signaux.

---

## 4. Diagramme du feedback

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

## 5. Invariant : Pas d'apprentissage autonome

Aucun modèle ne peut :

- s'entraîner sans déclencheur explicite,
- modifier sa propre logique,
- créer de nouveaux comportements.

Tout réentraînement neural produit une **nouvelle version** archivée — la précédente reste accessible.

---

## 6. Invariant : Thérapie contrôlée

`PsychiatricCore` peut :

- désactiver un module défaillant,
- le réactiver après recovery,
- ajuster sa santé.

Mais ne peut pas :

- modifier la logique du module,
- modifier les règles ICT/SMC.

---

## 7. Invariant : Pas de feedback implicite

Aucun module ne peut déduire :

- une performance,
- une tendance,
- une priorité

en dehors des tables officielles. Toute lecture passe par `bot_trading.*`.
