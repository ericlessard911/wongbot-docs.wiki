# Risk Management — WONG ULTRA-SAFE

> **Source** : `risk/*.py`\
> Voir aussi : [[Position Sizing]] · [[Exposure Policy]] · [[SL TP Cost Construction]] · [[Invariants 03 Securite]]

---

## Philosophie

Le système de gestion du risque WongBot — surnommé **WONG ULTRA-SAFE** — est conçu pour préserver le capital avant tout. Ses garde-fous sont en couches multiples : limites par trade, limites par session, limites par jour, limites globales.

Le Guardian peut toujours décider de ne **pas** trader, même si tous les autres signaux sont favorables. Voir [[Invariants 03 Securite]] §2.

---

## Paramètres clés

ParamètreValeurDescription`MAX_PORTFOLIO_RISK`10 %Capital exposé simultanément maximum`MAX_DAILY_LOSS`2 %Circuit breaker quotidien`MAX_DRAWDOWN`20 %Arrêt système si dépassé`RISK_PER_TRADE`2 %Risque par trade`MIN_RISK_REWARD`2.5RR minimum pour `take_trade=TRUEMAX_STOP_LOSS_PCT`2 %SL maximum en % du prix`MAX_LEVERAGE`3×Maximum`MIN_CONFIDENCE_EXECUTE`0.70Confidence minimum pour exécution

---

## Échelle de leverage par confidence

ConfidenceLeverage&lt; 0.700× (pas d'exécution)0.70 – 0.791×0.80 – 0.892×≥ 0.903× (cap)

---

## Couches de protection

### 1. Pré-trade (Guardian)

- 18 gates séquentiels (cf. [[Orchestrator Finalize]]).
- Validation du `confidence_after_cost`.
- Validation du RR minimum.
- Cost drag tier vert / jaune (rejet si rouge).

### 2. Sizing (`risk/position_sizing.py`)

- Calcul de la taille en fonction de :
  - capital disponible,
  - distance SL en pips,
  - asset class (crypto vs forex/métaux),
  - régime de volatilité,
  - état cognitif (`PolicyGateHelper`).

> Détails : [[Position Sizing]].

### 3. Exposure (`risk/exposure_policy.py`)

- Limite directionnelle (4 max crypto même direction).
- Limite par broker.
- `safe_mode` global.
- Friday Close Guard.

> Détails : [[Exposure Policy]].

### 4. Post-trade (TradeShadow)

- Surveillance temps réel des SL drift.
- Cooldown SL consécutifs (10 / 30 / 90 min selon nombre).
- Stale trade detection.
- Fermeture automatique des positions invalides.

---

## Différences crypto vs forex / métaux

FeatureCRYPTOFOREX / MÉTAUX**Modèle cost drag**0.10 % du prix d'entrée (frais maker Bitget)Modèle pips (spread + commission)**Trigger SL drift**1.0 %0.3 %**SL min residual**0.3 %0.1 %**sweep_sentinel**DÉSACTIVÉACTIF**Playbooks ORB / OPR / DXY**DÉSACTIVÉSACTIFS

---

## Friday Close Guard

Heure (UTC)ActionScope**14:00**Mode LTF-onlyForex / métaux (bloque 4h, 12h, 1d, 1w)**21:00**Annule les ordres PENDINGTous forex / métaux**21:30**Ferme automatiquement les positionsTous forex / métaux

- **CRYPTO** non affecté (marché 24/7).
- TFs autorisés vendredi : `{5m, 15m, 1h}`.
- TFs bloqués vendredi : `{4h, 12h, 1d, 1w}`.

---

## États cognitifs et risque

État`take_tradeentry_risk_multmgmt_risk_mult`Effet**NORMAL**True1.01.0Opération complète**REDUCE_RISK**True0.51.0Sizing réduit 50 %**HOLD**False0.00.8SL serré, pas de nouveau trade**EMERGENCY**False0.00.25SL très serré, pas de nouveau trade

> Détails : [[Exposure Policy]].
