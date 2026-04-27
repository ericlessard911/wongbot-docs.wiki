# Construction SL/TP et Cost Drag

> **Sources** : `plan_generator/*.py`, `decision/cost_drag_calculator.py`\
> Voir aussi : [[EntrySelector Models]] · [[ConfidenceEngine]] · [[Risk Management ULTRA SAFE]]

---

## Construction du Stop Loss

Le SL est construit à partir d'un point structurel pertinent + un buffer d'ATR :

```
sl_distance_pips = max(
    structural_pivot_distance,
    atr × atr_multiplier
) + buffer_pips
```

VariableSource`structural_pivot_distance`Distance jusqu'au swing high/low pertinent`atr`ATR du timeframe d'exécution`atr_multiplier`Configurable par TF dans `module_tuningbuffer_pips`Asset-class dependent (forex : 1–2 pips, crypto : 0.05 % typique)

### Validation SL

VérificationAction si KO`sl_price > 0` (forex/métaux)Rejet `SL_NEGATIVE_PRICEsl_distance_pips > MIN_SL_DISTANCE`Rejet `SL_TOO_TIGHTsl_distance_pct < MAX_STOP_LOSS_PCT` (2 %)Rejet `SL_TOO_WIDE`Direction cohérente (LONG : SL &lt; entry, SHORT : SL &gt; entry)Rejet `SL_WRONG_SIDE`

---

## Construction du Take Profit

```
tp_distance_pips = sl_distance_pips × planned_rr
tp_price = entry_price ± tp_distance (selon direction)
```

Le `planned_rr` provient du playbook (typiquement entre 2.5 et 5.0). Le minimum acceptable est `MIN_RISK_REWARD = 2.5`.

### Validation TP

VérificationAction si KO`tp_distance_pips > 0`Rejet `TP_INVALIDtp_distance / sl_distance ≥ MIN_RISK_REWARD`Rejet `RR_TOO_LOW`TP ne touche pas un niveau de résistance/support contraire avantRejet `TP_BLOCKED_BY_LEVEL`

### TP2 et BE

Certains playbooks définissent un `tp2_price` (cible étendue) et un `sl_be_price` (Break-Even). Le `BreakevenManager` (dans `manager/trade_shadow.py`) déplace le SL vers BE quand le prix atteint `activation_r` (typiquement 1.0R). À ce moment :

- partial close à `partial_close_at_r` (typiquement 0.7–1.0R) — ferme une partie de la position.
- SL déplacé à BE (entry_price ± buffer_pips).

---

## Cost Drag

Le **cost drag** mesure la part du TP grignotée par les coûts de trading (spread, commission, slippage estimé) :

```
cost_drag = cost_total_pips / tp_distance_pips
confidence_after_cost = confidence_raw × (1 − cost_drag)
rr_after_cost = rr_before_cost × (1 − cost_drag)
```

### Composantes

ComposanteSource`cost_spread_pips`Spread courant (par broker)`cost_commission_pips`Commission convertie en pips`cost_slippage_est_pips`Slippage estimé (basé sur historique du broker / volatilité)`cost_total_pips`Somme des trois

### Tiers

TierPlage `cost_drag`Action**GREEN**&lt; 0.30Trade OK**YELLOW**0.30 – 0.60Trade OK avec confidence réduite**RED**&gt; 0.60Rejet `COST_DRAG_LETHAL`

### `NO_EDGE_AFTER_COST`

Si `confidence_after_cost < 0.20` après application du cost drag, le Guardian Final rejette avec `NO_EDGE_AFTER_COST`.\
Détails : [[Guardian Final Gate]].

---

## Différences crypto vs forex

ConceptCRYPTOFOREX / MÉTAUX**Modèle cost**0.10 % du prix d'entrée (frais maker Bitget)Modèle pips (spread + commission)**SL drift trigger**1.0 %0.3 %**SL min residual**0.3 %0.1 %**buffer_pips**0.05 % du prix1–2 pips

---

## Persistance

Le contexte de coût est persisté dans `decisions` :

ColonneContenu`cost_total_pips`Coût total estimé en pips`cost_spread_pips`Spread`cost_commission_pips`Commission`cost_slippage_est_pips`Slippage estimé`tp_distance_pips`Distance entry → TP`sl_distance_pips`Distance entry → SL`cost_ratio_tier`GREEN / YELLOW / RED`cost_audit_snapshot`JSONB complet du calcul`rr_before_cost`, `rr_after_cost`RR brut et net`confidence_after_cost`Confidence post-coûts

---

## Invariants respectés

- [[Invariants 03 Securite]] §7 — SL/TP obligatoires.
- [[Invariants 06 Confiance]] §3 — confidence_after_cost obligatoire.
- [[Invariants 15 Contrats]] §7 — pas de trade sans direction explicite.
