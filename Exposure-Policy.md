# Exposure Policy & PolicyGateHelper

> **Source** : `decision/policy_gate_helper.py`, `risk/friday_close_guard.py`\
> Voir aussi : [[Risk Management ULTRA SAFE]] · [[Position Sizing]]

---

## États cognitifs (PolicyGateHelper)

Le `PolicyGateHelper` lit la table `cognitive_state`. Le `CognitiveCore` écrit ; le `PolicyGateHelper` lit.

Étattake_tradeentry_risk_multmgmt_risk_multEffet**NORMAL**True1.01.0Opération complète**REDUCE_RISK**True0.51.0Sizing à 50 %**HOLD**False0.00.8SL serré, pas de nouveau trade**EMERGENCY**False0.00.25SL très serré, pas de nouveau trade

**Double-lock (HOLD / EMERGENCY)** : `take_trade=False` ET `entry_risk_mult=0.0` simultanément.

- `entry_risk_mult` → `RiskManager.adjusted_risk_percent`.
- `mgmt_risk_mult` → resserrement SL par `TradeShadow`.

---

## Friday Close Guard

Heure (UTC)ActionScope**14:00**Mode LTF-onlyForex / métaux (bloque 4h, 12h, 1d, 1w)**21:00**Annule les ordres PENDINGTous forex / métaux**21:30**Ferme automatiquement les positionsTous forex / métaux

- **CRYPTO** non affecté (marché 24/7).
- TFs autorisés vendredi : `{5m, 15m, 1h}`.
- TFs bloqués vendredi : `{4h, 12h, 1d, 1w}`.

> ⚠️ Le Friday Close Guard est la **seule** fonction du système qui ferme automatiquement des positions. Aucune autre logique d'auto-close n'existe (cf. [[Invariants 03 Securite]] §8).

---

## Blocages PreCheckEngine

### Block total (`safe_mode = True`)

- `guardian_stress ≥ 0.90`.
- `volatility == "high"`.
- `system.freeze == True`.
- `news impact == "high"` AND `minutes_to_event ≤ 90`.
- Candles stale &gt; 45 min.

### Block partiel

- FOREX / MÉTAUX fermé (week-end, jour férié, inter-session).
- Spreads trop larges (`ForexSpreadSentinel`).

---

## Limites de positions

CodeTrigger`OPEN_POSITION_EXISTS`Position déjà ouverte sur le symbol`POSITION_LIMIT_REACHED`Limite broker atteinte`INSUFFICIENT_MARGIN`Capital insuffisant`DIRECTIONAL_OVEREXPOSURE`Maximum 4 positions crypto même direction`PORTFOLIO_RISK_EXCEEDEDMAX_PORTFOLIO_RISK` (10 %) dépassé

---

## Invariants respectés

- [[Invariants 03 Securite]] §6 — pas de trade hors session.
- [[Invariants 03 Securite]] §8 — pas de position orpheline.
- [[Invariants 09 Guardian]] §1 — autorité absolue du Guardian.
