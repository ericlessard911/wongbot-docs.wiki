# Carte cognitive

> Voir aussi : [[Architecture Overview]] · [[Cognitive Feedback Loop]] · [[Sentinels Overview]]

WongBot opère selon **6 couches cognitives** qui transforment progressivement l'information.

---

```mermaid
graph LR
    P[1. PERCEPTION<br/>Sentinels] --> C[2. CONTEXTE<br/>Confluence]
    C --> D[3. DÉCISION<br/>Playbooks + Engine]
    D --> V[4. VALIDATION<br/>Guardian + Gates]
    V --> E[5. EXÉCUTION<br/>Broker APIs]
    E --> F[6. FEEDBACK<br/>Neural / Meta / Cognitive]
    F -.->|mises à jour des poids| P
```

---

## Couche 1 — PERCEPTION (Sentinels)

| Attribut | Détail |
|---|---|
| **Rôle** | Détecter les événements bruts du marché |
| **Modules** | 33+ sentinels spécialisés |
| **Sortie** | Signaux écrits dans `bot_trading.sentinels_tracking` |
| **Règle** | Détection uniquement — **aucune décision** |

## Couche 2 — CONTEXTE (Confluence)

| Attribut | Détail |
|---|---|
| **Rôle** | Agréger les signaux en une vue cohérente du marché |
| **Composants** | `ConfluenceEngine`, `RegimeModel`, `LiquidityContext`, `StructureInterpreter` |
| **Sortie** | `market_regime`, `structural_bias`, `signal_alignment`, `confluence_score` |

## Couche 3 — DÉCISION (Playbooks + DecisionEngine)

| Attribut | Détail |
|---|---|
| **Rôle** | Évaluer les opportunités de trading |
| **Composants** | `PlaybookEngine T3++`, `DecisionEngine V8` |
| **Sortie** | Score de confiance, plan entry/SL/TP |

## Couche 4 — VALIDATION (Guardian + Gates)

| Attribut | Détail |
|---|---|
| **Rôle** | Protection du capital avant exécution |
| **Gates** | 18 gates de validation structurelle séquentiels |
| **Guardian** | Protection capital en 3 phases (PRECHECK / PROPOSAL / FINAL) |
| **Règle** | **Le Guardian a toujours autorité sur la logique stratégique** |

## Couche 5 — EXÉCUTION (Broker APIs)

| Attribut | Détail |
|---|---|
| **Rôle** | Placement d'ordres, surveillance des positions, tracking |
| **Composants** | `DecisionExecutorBridge`, `ExecutionEligibilityEngine` |
| **Règle** | L'exécution n'influence **pas** la logique décisionnelle |

## Couche 6 — FEEDBACK (Neural / Meta / Cognitive)

| Attribut | Détail |
|---|---|
| **Rôle** | Enregistrer les outcomes, ajuster les poids |
| **Composants** | `NeuralNetworkManager`, `MetaCluster`, `CognitiveCore`, `PsychiatricCore` |
| **Sortie** | Mises à jour de `module_tuning` (weights, health, trust) |

---

## Principes cognitifs fondateurs

1. La détection des signaux est **séparée** de la logique décisionnelle.
2. Les décisions reposent sur **plusieurs signaux indépendants** (3 piliers).
3. La validation du risque **a toujours autorité** sur la logique stratégique.
4. L'évaluation des trades **privilégie la qualité du raisonnement**.
5. La confiance est calculée **une seule fois** (single application point).
6. `direction = neutral` d'un sentinel = **abstention** (`score = 0.0`), pas un vote faible.

> Ces principes sont formalisés comme invariants dans le [[State of Truth]].
