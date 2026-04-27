# Architecture — Vue d'ensemble

> Voir aussi : [[State of Truth]] · [[Architecture Layers]] · [[Cognitive Map]] · [[Folder Structure]]

---

## Diagramme système

```mermaid
graph TB
    subgraph "L0 : System Control"
        RL[realtime_loop.py]
        PCE[PreCheckEngine]
        FSF[forex_session_filter]
    end

    subgraph "L1 : Market Sensing"
        SO[SentinelOrchestrator]
        S33["33+ Sentinels"]
        DL[data_loader]
    end

    subgraph "L1.5 : Market Structure"
        MS[market_structure.py]
        IE[indicator_engine.py]
    end

    subgraph "L2 : Orchestration"
        OCE[orchestrator_core_enhanced]
        OF[orchestrator_finalize]
    end

    subgraph "L3 : Decision Logic"
        DE[DecisionEngine V8]
        CE[ConfidenceEngine]
        PR[playbook_runner]
        PE[PlaybookEngine T3++]
    end

    subgraph "L4 : Validation"
        GG[Guardian Gates]
        GR[guardian_ruleset]
        BE[BiasEngine HTF]
        CDC[cost_drag_calculator]
    end

    subgraph "L5 : Execution"
        DEB[decision_executor_bridge]
        EEE[ExecutionEligibilityEngine]
        BRK["Broker Connectors"]
    end

    subgraph "L6 : Cognitive / Feedback"
        MC[MetaCluster]
        NNM[NeuralNetworkManager]
        CC[CognitiveCore]
        TS[TradeShadow]
    end

    subgraph "L7 : Persistence"
        PG[(PostgreSQL 17.6)]
    end

    RL --> PCE --> SO --> S33
    S33 --> DL
    SO --> MS --> IE
    IE --> OCE --> OF
    OF --> DE --> CE
    CE --> PR --> PE
    PE --> GG --> GR
    GR --> BE --> CDC
    CDC --> DEB --> EEE --> BRK
    BRK --> MC --> NNM --> CC
    CC --> TS
    TS --> PG
```

---

## Frontières clés

FrontièreSourceCible**SENTINELS**Modules sentinel`bot_trading.sentinels_tracking`**SIGNALS**`signal_generator.pybot_trading.signals`**DECISIONS**`decision_builder.pybot_trading.decisions`**TRADES**`decision_executor_bridge.pybot_trading.trades` / `virtual_trades`**GUARDIAN**ValideN'écrit jamais dans `trades`**NEURAL / META**Lit `decisions`Met à jour les poids dans `module_tuning`

---

## Principes de conception

1. **Séparation des préoccupations** — les modules de détection ne décident jamais.
2. **Confiance multi-pilier** — aucune source unique ne pilote le score final.
3. **Override du risque** — le Guardian a toujours autorité sur la logique stratégique.
4. **Qualité plutôt que quantité** — la qualité du raisonnement prime sur le volume de signaux.
5. **Application unique** — la confiance est calculée une seule fois (pas de double comptage).
6. **Neutre = abstention** — `direction: neutral` d'un sentinel signifie `score = 0.0`, pas un vote faible.

> Voir le détail des règles immuables dans le [[State of Truth]].

---

## Les 8 couches

WongBot est organisé en 8 couches strictes (L0 à L7), chacune avec un rôle unique. Le détail file-par-file se trouve dans [[Architecture Layers]].

CoucheRôlePage**L0**System Control[[Architecture Layers]]**L1**Sentinels (détection)[[Sentinels Overview]]**L1.5**Market Structure[[Architecture Layers]]**L2**Orchestration[[Pipeline Phases]] · [[Orchestrator Finalize]]**L3**Decision Logic[[DecisionEngine V8]] · [[ConfidenceEngine]] · [[Playbooks Overview]]**L4**Validation (Guardian)[[Guardian Gates Overview]]**L5**Execution[[Broker Connectors]]**L6**Cognitive / Feedback[[Cognitive Feedback Loop]]**L7**Persistence[[Database Schema]]

> L'invariant qui interdit de sauter ou modifier une couche est documenté dans [[Invariants 13 Architecture]].
