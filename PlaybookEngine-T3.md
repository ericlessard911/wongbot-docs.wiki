# PlaybookEngine T3++ — Moteur d'arbitrage

> **Fichier** : `playbooks/playbook_engine.py`\
> Voir aussi : [[Playbooks Overview]] · [[Playbooks Catalog]] · [[Invariants 07 Playbooks]]

---

## Rôle

Le **PlaybookEngine T3++** est l'arbitre central des playbooks. Il :

1. Construit le contexte commun pour tous les playbooks candidats.
2. Lance chaque playbook avec ce contexte.
3. Collecte les plans retournés.
4. Filtre les plans `inactive` ou `rejected`.
5. Score les candidats restants.
6. Sélectionne le **meilleur candidat** selon une combinaison priorité + cohérence + score.

---

## Construction du contexte (`build_t3_context`)

Le contexte t3 contient :

CléSource`symbol`, `timeframe`Cycle courant`direction_hint`Biais HTF (`BiasEngine`)`confluence`Sortie de `ConfluenceEnginesentinels`Dict des sorties de tous les sentinels actifs`structuremarket_structure` (BOS, CHoCH, swing high/low)`phase`Phase Wyckoff (`cyclemaster_sentinel`)`regime`Régime de marché (TREND / RANGE / TRANSITION)`volatility`Régime de volatilité`ob`, `breaker`, `fvg`, `sweep`Zones structurelles actives`module_params`Paramètres `module_tuning` du playbook

> **Critique** : la `phase` doit être propagée depuis `cyclemaster_sentinel` jusqu'au playbook. Une `phase=None` désactive plusieurs playbooks (cf. [[Invariants 05 Propagation]] §2).

---

## Cycle de sélection

```mermaid
graph TD
    SO[Sortie sentinels<br/>+ structure + confluence] --> CTX[build_t3_context]
    CTX --> CR[_collect_router_candidates]
    CR --> EX1[playbook A.execute]
    CR --> EX2[playbook B.execute]
    CR --> EX3[playbook C.execute]
    EX1 --> NORM[_normalize_result]
    EX2 --> NORM
    EX3 --> NORM
    NORM --> FILT[Filtre status confirmed/partial]
    FILT --> SCORE[Scoring T3++]
    SCORE --> WIN[Winner]
    WIN --> DE[DecisionEngine]
```

---

## Statuts acceptés

Un plan candidat doit avoir l'un des statuts suivants pour être considéré :

StatutDescription`confirmed`Plan complet, tous les critères ICT remplis`partial`Plan acceptable avec confluence partielle

Les statuts ignorés :

StatutConséquence`rejected`Le playbook a évalué le contexte et a rejeté`inactive`Pas de setup détecté (pas de candidat)`error`Exception levée — fallback fail-closed

> Le filtrage est **case-insensitive** (`str(status).lower() in ("confirmed","partial")`).

---

## Scoring T3++

Chaque candidat reçoit un score composite basé sur :

CritèrePoidsConfluence alignéeélevéTier ICT du modèle d'entrée (cf. [[EntrySelector Models]])élevéRR planifiémoyenConfidence du playbookmoyenPhase Wyckoff cohérentemoyenSession timingfaible

Le candidat avec le meilleur score est sélectionné. En cas d'égalité, la priorité va au tier ICT supérieur.

---

## Garde-fous

- **Court-circuit fail-closed** : si `_collect_router_candidates` lève une exception, le candidat est marqué `rejected` avec un `reason_code` traçable, le pipeline continue avec les autres candidats sans crash.
- **Logs warning** : `_safe_execute_with_fallback` log les erreurs en `WARNING` (pas `DEBUG`) pour diagnostic rapide.
- **No phase, no playbook** : sans `phase` propagée, les playbooks phase-dependent (`accum_orderflow`, `judas_swing`, etc.) renvoient `inactive` plutôt que de risquer une décision incohérente.

---

## Invariants respectés

- [[Invariants 07 Playbooks]] §8 — pas d'auto-priorisation des playbooks.
- [[Invariants 05 Propagation]] §2 — propagation de la phase obligatoire.
- [[Invariants 13 Architecture]] §5 — pas de logique dans les orchestrateurs (le PlaybookEngine arbitre, ne décide pas).
