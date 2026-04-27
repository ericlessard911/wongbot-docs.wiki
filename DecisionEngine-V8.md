# DecisionEngine V8

> **Fichier** : `decision/decision_engine.py`\
****Classe** : `DecisionEngineV8`\
> Voir aussi : [[ConfidenceEngine]] · [[Pipeline Phases]] · [[Orchestrator Finalize]]

---

## Vue d'ensemble

Le `DecisionEngine` est le **contrôleur principal du pipeline**. Il coordonne tous les modules et produit la décision finalisée. Il s'exécute une fois par cycle, par couple `(symbol, timeframe)`.

---

## Séquence de coordination

```mermaid
graph TD
    A[1. PreCheckEngine] --> B[2. Filtres de session]
    B --> C[3. MarketWeatherEngine]
    C --> D[4. MoodPolicyGate]
    D --> E[5. SentinelOrchestrator<br/>33+ sentinels]
    E --> F[6. SignalGenerator]
    F --> G[7. IndicatorEngine]
    G --> H[8. MarketStructure]
    H --> I[9. OrchestratorCore<br/>workers parallèles]
    I --> J[10. Finalization<br/>18 gates]
    J --> K[11. Déduplication]
    K --> L[12. Shadow post-pass]
    L --> M[13. MetaCluster + Neural]
    M --> N[14. CognitiveCore]
    N --> O[15. Scoring EES]
    O --> P[16. DecisionExecutorBridge]
```

---

## Sortie

Chaque cycle produit une décision dans `bot_trading.decisions` avec, entre autres :

ChampTypeRôle`take_trade`boolVerdict final`gate_status`text`processed` / `rejected` / `expiredreason_code`textCode canonique du rejet (si applicable)`confidence`floatConfidence finale post-cost`confidence_after_cost`floatIdem (cohérent avec ConfidenceEngine)`trade_grade`text`A` / `B` / `C` / `Draw_decision`jsonbContexte complet du cycle

> Détails : [[Database Tables Reference]].

---

## Trade grades

Attribués par `decision_builder.py`. Stockés dans `decisions.trade_grade` :

GradeDescription**A**Confluence forte, multi-pilier aligné, session OK**B**Confluence adéquate, alignement partiel**C**Marginal (pilier unique, off-session, ou sans CHoCH)**D**Près du rejet (passe les gates mais faible sur tous les critères)

> La grading n'est **pas** un veto de décision — c'est une qualification de la décision déjà prise. Les invariants de Guardian (§[[Invariants 09 Guardian]]) restent souverains.

---

## Invariants respectés

- [[Invariants 01 Structurels]] §3 — séparation stricte des couches.
- [[Invariants 06 Confiance]] §1 — application unique de la confiance.
- [[Invariants 13 Architecture]] §5 — pas de logique dans les orchestrateurs.
