# EntrySelector — 6 modèles ICT

> **Source** : `plan_generator/entry_schematics.py` (`EntrySelector`)\
****Appelé par** : `playbooks/playbook_engine.py` (via `_price_candidate()`)\
> Voir aussi : [[ICT SMC Reference]] · [[SL TP Cost Construction]]

---

## Principe

L'`EntrySelector` produit le prix d'entrée optimal selon 6 modèles ICT, classés par tier (priorité). Le **modèle le plus fort disponible** est sélectionné — la priorité est ICT-orthodoxe : sweep + FVG + MSS &gt; OB mitigation &gt; breaker &gt; OTE &gt; range manipulation &gt; FVG continuation.

---

## Tier 30 — Sweep_FVG_MSS (le plus fort)

AttributDétail**Pattern**Sweep + FVG en displacement + CHoCH (Market Structure Shift)**Requirements**Sweep confirmé + FVG actif + MSS (reversal structurel)**Note**Modèle le plus fort — exige les 3 composants alignés

## Tier 25 — OB Mitigation

AttributDétail**Pattern**Retour vers un Order Block (mitigation = test de la zone)**Entry**Ligne proximale de l'OB (règle ICT — pas le midpoint)

## Tier 20 — Breaker Retest

AttributDétail**Pattern**Retour vers un Breaker Block (OB échoué qui a flippé direction)**Note**Score 20 — utilisé quand un OB précédent a été traversé

## Tier 15 — OTE (Optimal Trade Entry)

AttributDétail**Pattern**Fibonacci 61.8 – 79 % du swing**Bullish**`buy_zone = [leg_high − range × 0.79, leg_high − range × 0.618]`**Bearish**`sell_zone = [leg_low + range × 0.618, leg_low + range × 0.79]`

## Tier 10 — Range Manipulation

AttributDétail**Pattern**PO3 — sweep d'un range + retour à l'intérieur (phase manipulation)

## Tier 5 — FVG Continuation (le plus faible)

AttributDétail**Pattern**FVG dans une tendance établie (momentum follow-through)

---

## Contexte requis (`entry_ctx`)

L'`EntrySelector` reçoit un contexte avec au moins :

CléSourceUtilisée par`structure`market_structure (swing high/low, BOS/CHoCH)OTE, Sweep_FVG_MSS`ob`order_blocks actifsOB Mitigation`breaker`breaker_blocks actifsBreaker Retest`fvg`fvg_zones actifsSweep_FVG_MSS, FVG Continuation`sweep`liquidity_sweeps validésSweep_FVG_MSS, Range Manipulation

Si une clé est absente, le tier correspondant est désactivé pour ce candidat. L'EntrySelector retombe sur le tier disponible suivant.

---

## Invariants respectés

- [[Invariants 01 Structurels]] §10 — règles ICT/SMC fondamentales (entry proximale OB, body de l'OB, etc.).
- [[Invariants 05 Propagation]] §3 — propagation breaker obligatoire.
- [[Invariants 05 Propagation]] §5 — propagation sweep obligatoire.
