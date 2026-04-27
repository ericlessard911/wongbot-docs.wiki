# Guardian — Vue d'ensemble des Gates

> **Sources** : `orchestrator/finalize/context_gates.py`, `guardian_final.py`, `decision_gate.py`\
> Voir aussi : [[Context Gates]] · [[Guardian Final Gate]] · [[Orchestrator Finalize]]

---

## Rôle

Le Guardian est la **couche de protection du capital** de WongBot. Il opère en 3 phases et valide chaque décision de trade avant exécution.

```mermaid
graph LR
    PC[PRECHECK<br/>System Health] --> PP[PROPOSAL<br/>Quality / Risk Impacts]
    PP --> FN[FINAL<br/>Hard YES/NO]
    FN -->|APPROVED| EX[Execution]
    FN -->|REJECT| DB[(Persistance<br/>du rejet)]
```

---

## Architecture 3-phase

PhaseSourceRôle**PRECHECK**`guardian_ruleset.py`Santé du système, validité de la session**PROPOSAL**`guardian_ruleset.py`Déclare des impacts QUALITY / RISK au ConfidenceEngine**FINAL**`guardian_ruleset.py`Veto dur sur la confidence finale

---

## Principe fondamental

> **Le Guardian a toujours autorité sur la logique stratégique.**\
> Aucun signal stratégique, aussi fort soit-il, ne peut bypasser un rejet Guardian.

Cet invariant est formalisé dans [[Invariants 09 Guardian]].

---

## Catégories de gates

CatégorieExemples**Mood / Cognitive**`apply_mood_veto`, états `PolicyGateHelper` (HOLD / EMERGENCY)**News**`check_news_blackout` (±15 min propfirm)**Structurel**`check_directional_consensus`, `check_htf_authority`**Contexte**Phase mismatch, fear bar, momentum fake, OB bearish on LONG**Coût**`NO_EDGE_AFTER_COST`, cost drag létal**Exécution**`SLIPPAGE_RR_KILL_SWITCH`, `CONSECUTIVE_SL_COOLDOWN`**Position**`DIRECTIONAL_OVEREXPOSURE`, `symbol_exclusivity`

> Détail par gate : [[Context Gates]] et [[Guardian Final Gate]].

---

## Reason codes

Chaque rejet produit un `reason_code` canonique, persisté dans `decisions.reason_code` et journalisé dans `gate_rejections`. Les codes sont bilingues FR/EN et stables dans le temps.

Exemples : `BIAS_MISSING`, `NO_EDGE_AFTER_COST`, `RR_NET_BELOW_FLOOR`, `CROSS_BROKER_OFFSET_RISK`, `PHASE_MISMATCH_VETO`, `NO_PLAYBOOK_CANDIDATE`.

---

## Invariants respectés

- [[Invariants 09 Guardian]] §1 — autorité absolue.
- [[Invariants 09 Guardian]] §2 — gates séquentiels, premier rejet décisif.
- [[Invariants 09 Guardian]] §6 — fail-closed : pas de gate permissif.
