# WongBot — Système algorithmique de trading institutionnel

> Bot algorithmique de qualité institutionnelle, opéré par un seul opérateur, fondé sur la méthodologie ICT/SMC.\
> Le **[[State of Truth]]** définit l'identité immuable du système.

---

## Vue d'ensemble

WongBot est un système modulaire conçu pour des environnements prop-firm. Il exécute des trades autonomes sur **deux marchés** en utilisant la méthodologie ICT (Inner Circle Trader) / SMC (Smart Money Concepts).

| Paramètre | Valeur |
|---|---|
| **Marchés** | Crypto Perpetuals (Bitget), Forex/Métaux (TradeLocker + MT5) |
| **Symbols actifs** | 24 (15 crypto + 9 forex/métaux) |
| **Timeframes** | 7 (5m, 15m, 30m, 1h, 4h, 1d, 1w) |
| **Flux de données par cycle** | 168 (24 × 7) |
| **Gates de pipeline** | 18 gates de validation séquentiels |
| **Sentinels** | 33+ modules de détection |
| **Playbooks** | 25+ templates ICT/SMC |
| **Base de données** | PostgreSQL 17.6 (~80+ tables, ~3.5 GB) |

### Crypto (Bitget Futures)

BTC, ETH, SOL, XRP, ADA, AVAX, DOGE, LINK, DOT, ARB, ATOM, NEAR, OP, BNB, SUI

### Forex / Métaux (TradeLocker HERO-FX + MT5 FTMO)

- **Majors** : EURUSD, GBPUSD, USDJPY, USDCAD, AUDUSD
- **Crosses** : EURJPY, GBPJPY, EURGBP
- **Métaux** : XAUUSD, XAGUSD

---

## Philosophie fondatrice

WongBot repose sur **quatre piliers** :

| Pilier | Description |
|---|---|
| 🔍 **Auditabilité** | Chaque décision est tracée à la milliseconde dans PostgreSQL |
| ↩️ **Réversibilité** | Poids neuronaux versionnés, configs historisées, paramètres adaptatifs archivés |
| 🧑‍💻 **Contrôle humain** | L'opérateur conserve le veto final sur toute décision |
| 🔁 **Reproductibilité** | À inputs identiques → outputs identiques |

Ces piliers se traduisent en règles immuables dans le **[[State of Truth]]**.

---

## Philosophie du pipeline

> **Reasoning first, gates last.**

- Chaque signal traverse plusieurs couches de validation indépendantes.
- Aucun module ne peut, seul, approuver un trade.
- La confiance est calculée par un moteur logit unifié (single application point).
- Les codes de rejet sont canoniques, bilingues FR/EN.
- Chaque décision est persistée en DB avant exécution.

Le détail des invariants : voir [[State of Truth]].

---

## Paramètres de risque

| Paramètre | Valeur |
|---|---|
| `MAX_PORTFOLIO_RISK` | 10 % du capital exposé simultanément |
| `MAX_DAILY_LOSS` | 2 % (circuit breaker quotidien) |
| `MAX_DRAWDOWN` | 20 % (arrêt système) |
| `RISK_PER_TRADE` | 2 % du capital |
| `MIN_RISK_REWARD` | 2.5 (RR minimum) |
| `MAX_STOP_LOSS_PCT` | 2 % du prix |
| `MAX_LEVERAGE` | 3× (échelle avec confidence : 70 % → 1×, 80–85 % → 2×, 90 %+ → 3×) |
| `MIN_CONFIDENCE_EXECUTE` | 0.70 |

Détails : [[Risk Management ULTRA SAFE]] · [[Position Sizing]] · [[Exposure Policy]].

---

## Architecture en 8 couches

```mermaid
graph TB
    L0[L0 System Control] --> L1[L1 Sentinels]
    L1 --> L15[L1.5 Market Structure]
    L15 --> L2[L2 Orchestration]
    L2 --> L3[L3 Decision Logic]
    L3 --> L4[L4 Guardian]
    L4 --> L5[L5 Execution]
    L5 --> L6[L6 Cognitive / Feedback]
    L6 --> L7[L7 Persistence]
```

Détails : [[Architecture Overview]] · [[Architecture Layers]] · [[Invariants 13 Architecture]].

---

## Couches d'observation et IA

WongBot embarque plusieurs systèmes d'IA et d'observation, **strictement séparés du runtime décisionnel** :

| Système | Rôle | Page |
|---|---|---|
| **Ollama Sentinel** | Surveillance locale, alertes, watchers cognitifs | [[Ollama Sentinel]] |
| **Wong Brain Analytics** | Introspection, autopsies, hypothèses testables | [[Wong Brain Analytics]] |
| **Gemini Bridge / Meta-GEM** | Audit externe via lecture sécurisée du repo | [[Gemini Bridge MetaGEM]] |
| **Claude (Chat + Code)** | Implémentation, refactor, investigation | [[AI Collaboration System]] |
| **Copilot** | Review inline en VS Code | [[AI Collaboration System]] |

> Aucun de ces agents n'intervient dans la chaîne décisionnelle du bot. Voir [[Invariants 11 Collaboration IA]].

---

## Navigation rapide

| Section | Pages |
|---|---|
| **State of Truth** | [[State of Truth]] · 15 invariants individuels |
| **Architecture** | [[Architecture Overview]] · [[Architecture Layers]] · [[Cognitive Map]] |
| **Pipeline** | [[Pipeline Overview]] · [[Pipeline Phases]] · [[Orchestrator Finalize]] |
| **Décision** | [[DecisionEngine V8]] · [[ConfidenceEngine]] · [[Confidence 3 Pillars]] · [[BiasEngine HTF]] |
| **Sentinels** | [[Sentinels Overview]] · [[Sentinels SMC Structure]] · [[Sentinels Momentum Flow]] |
| **Playbooks** | [[Playbooks Overview]] · [[Playbooks Catalog]] · [[PlaybookEngine T3]] |
| **Risque** | [[Risk Management ULTRA SAFE]] · [[Position Sizing]] · [[Exposure Policy]] |
| **Guardian** | [[Guardian Gates Overview]] · [[Context Gates]] · [[Guardian Final Gate]] |
| **Database** | [[Database Schema]] · [[Database Tables Reference]] · [[GEM Diagnostic Queries]] |
| **ICT/SMC** | [[ICT SMC Reference]] · [[EntrySelector Models]] · [[SL TP Cost Construction]] |
| **Infrastructure** | [[Web Interfaces]] · [[Nginx Ngrok]] · [[Launcher LaunchDash]] |
| **IA & Observation** | [[Ollama Sentinel]] · [[Wong Brain Analytics]] · [[Gemini Bridge MetaGEM]] · [[AI Collaboration System]] |
| **Guide dev** | [[Developer Guide]] · [[Coding Conventions]] · [[Useful Commands]] · [[Glossary]] |

---

*Wiki en français — termes techniques (sentinel, playbook, gate, ConfidenceEngine, etc.) conservés en anglais pour cohérence avec le code.*
