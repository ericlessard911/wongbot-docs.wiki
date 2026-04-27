# Position Sizing

> **Source** : `risk/position_sizing.py`\
> Voir aussi : [[Risk Management ULTRA SAFE]] · [[Exposure Policy]] · [[SL TP Cost Construction]]

---

## Formule centrale

```
size = (capital × risk_pct × entry_risk_mult × vol_multiplier) / sl_distance_pips_pip_value
```

VariableSource`capital`Capital disponible sur le broker`risk_pctRISK_PER_TRADE` ajusté par confidence (typiquement 2 %)`entry_risk_mult`Issu de `PolicyGateHelper` (NORMAL = 1.0, REDUCE_RISK = 0.5, HOLD/EMERGENCY = 0.0)`vol_multiplier`Ajustement par régime de volatilité (LOW = 1.0, NORMAL = 1.0, HIGH = 0.7)`sl_distance_pips`Distance SL en pips depuis l'entrée`pip_value`Valeur d'un pip pour ce symbol (asset-class dependent)

Le résultat est arrondi selon les règles du broker (lot step pour MT5, contract size pour Bitget).

---

## Asset class detection

**Source** : `utils/asset_class.py`

```python
is_crypto(symbol)   # → "crypto"
is_forex(symbol)    # → "forex"
get_asset_class()   # → "crypto" | "forex" | "metals" | "indices"
```

Utilisé par `cost_drag.py`, `trade_shadow.py`, `sweep_sentinel.py`, et la majorité des playbooks.

---

## Volatility multiplier

RégimeMultiplierLOW1.0NORMAL1.0HIGH0.7EXTREME0.5

Le régime est calculé par `volatility_regime_sentinel` à partir d'ATR normalisé.

---

## Pré-validations

Avant de produire un sizing, le module vérifie :

1. `capital > 0` et accessible côté broker.
2. `sl_distance_pips > 0` (pas de SL au prix d'entrée).
3. `pip_value` connu pour le symbol.
4. `entry_risk_mult > 0` (sinon → pas de trade).

Si l'une de ces conditions échoue → fail-closed (cf. [[Invariants 03 Securite]] §1).

---

## Persistance

Le sizing produit est persisté dans `decisions` :

ColonneContenu`position_sizing_adjusted_size`Taille finale envoyée au broker`position_sizing_base_size`Taille avant ajustements (vol, mood)`position_sizing_vol_multiplier`Multiplicateur de volatilité appliqué`position_sizing_vol_regime`Régime utilisé`position_sizing_risk_pctrisk_pct` effectif

---

## Garde-fous

- **Cap du leverage** : ne dépasse jamais `MAX_LEVERAGE` (3×).
- **Risk per trade** : capé à `RISK_PER_TRADE` (2 %).
- **Portfolio risk** : si l'ouverture violerait `MAX_PORTFOLIO_RISK` (10 %) → rejet `PORTFOLIO_RISK_EXCEEDED`.
- **Insufficient margin** : si la marge requise &gt; marge dispo → rejet `INSUFFICIENT_MARGIN`.
