# Context Gates — Référence détaillée

> **Source** : `orchestrator/finalize/context_gates.py`\
> Voir aussi : [[Guardian Gates Overview]] · [[Guardian Final Gate]] · [[Orchestrator Finalize]]

---

## BEARISH_OB_LONG_ENTRY_BLOCKED

- **Condition** : `direction = LONG` AND `entry_price` à l'intérieur d'une OB bearish active (`strength ≥ 0.50`).
- **Action** : Rejet hard.
- **Rationale** : OB bearish = zone d'offre, pas un support.

## PHASE_MISMATCH_VETO

- **Condition A** : `ema_pinch.phase == DISTRIBUTION` AND `direction = LONG` AND `confidence ≥ 0.30`.
- **Condition B** : `ema_pinch.phase == ACCUMULATION` AND `direction = SHORT`.
- **Action** : Rejet hard.
- **Rationale** : LONG en distribution = entrée dans une zone de vente active.

## FEARBAR_DISTRIBUTION_VETO

- **Condition** : `fearbar.confidence ≥ 0.85` AND fearbar bearish AND `ema_pinch = DISTRIBUTION`.
- **Action** : Rejet hard sur LONG uniquement.
- **Seuil** : 0.85 (pas 1.0) pour capturer les cas pré-extrêmes.

## MOMENTUM_FAKE_VETO

- **Trigger** : `transition_detector` ADX ≥ 35 sans BOS confirmé → `STATE_MOMENTUM_FAKE`.
- **Action** : Rejet hard.

## RSI_GATE_2F

- **S'applique à** : `smc_scalp_intraday` (SMC-07).
- **Règle** : LONG en RSI overbought / SHORT en RSI oversold → rejet hard.
- **Code** : `RSI_CONTEXT_BLOCK`.

## FVG_RANGE_BLOCKED

- **Condition** : `compression_ratio > 0.70` AND trigger FVG.
- **Rationale** : FVG en régime range = faible follow-through.

## FVG_NO_DISPLACEMENT

- **Condition** : Sweep sans displacement post-sweep validé.
- **Bypass** : `displacement_sentinel.score ≥ 0.85` → `DISPLACEMENT_MOMENTUM_BYPASS`.

## HARD_GATE_SRG — Structure Risk Gate (CCM)

- **Condition** : `continuation_confidence_multiplier < 0.15`.
- **Code** : `STRUCTURE_RISK_HIGH`.
- **Rationale** : protège contre les setups mono-pilier en tunnel vision.

## SLIPPAGE_RR_KILL_SWITCH

- **Source** : `decision_executor_bridge.py`.
- **Trigger** : RR effectif &lt; RR planifié × 0.85 (dégradation &gt; 15 % au moment de l'exécution).
- **Calcul** : query candle 1m → prix marché → recalcul RR avec slippage réel.
- **Fail-open** : si la candle est indisponible (évite les faux rejets).

## CONSECUTIVE_SL_COOLDOWN

- **Source** : `trade_shadow.py`.
- **Règles par symbol** :
  - 1 SL → cooldown 10 min,
  - 2 SL → 30 min,
  - 3+ SL → 90 min.

## DIRECTIONAL_OVEREXPOSURE

- **Source** : `context_gates.py`.
- **Limite** : maximum 4 positions crypto simultanées dans la même direction.

## CLOSE_15M_MISSING

- **Source** : `decision_gate.py`.
- **Condition** : `exec_tf ∈ {15m, 30m}` AND `close_15m IS NULL` → rejet hard.
- **Validation directionnelle** : LONG si `close_15m < entry` → `CLOSE_15M_BELOW_ENTRY`.
- **Fail-closed** — pas de passage si la donnée est absente.

---

## Cascade d'extraction du score de confluence

`context_gates` extrait `confluence_score` selon une cascade de fallbacks (pour résilience contre les changements de contrat) :

```
results["confluence_score"] or None
nested_score.confidence_clamped
nested_score.confidence_composite
nested_score.confidence
confluence.confidence
confluence.confluence_score
confluence.score
core_packet.confluence_score
core_packet.score
```

> ⚠️ Le `or None` empêche un `0.0` falsy de bloquer les fallbacks suivants.

---

## Invariants respectés

- [[Invariants 09 Guardian]] §3 — pas de décision implicite.
- [[Invariants 03 Securite]] §1 — fail-closed sur données manquantes.
- [[Invariants 05 Propagation]] §4 — displacement obligatoire pour FVG.
