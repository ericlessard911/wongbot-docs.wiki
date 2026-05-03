# Po3 Core

## Fonctionnalite

Le module Po3 Core est un moteur de detection des patterns "Power Of 3" (PO3) dans les donnees OHLCV. Il identifie les phases d'accumulation (compression de range), de manipulation (sweep + retour dans range) et d'expansion (deplacement + breakout). Ce module est le point de verite unique pour la logique PO3 et est importe par tous les modules confluence et playbook.

Il est invoque par le confluence_engine pour enrichir les signaux, par le playbook_engine pour generer des decisions, et peut fonctionner en standalone pour analyser des donnees historiques. Il produit des scores de confiance (0-1) et des niveaux techniques (range_high/low, sweep, displacement) pour guider les decisions de trading.

## Aspects techniques

- Type de module : engine
- Inputs : DataFrame OHLCV, timeframe, configuration PO3, contexte de confluence
- Outputs : dictionnaire avec phase (none/accumulation/manipulation/expansion/complete), direction (bullish/bearish/neutral), score de confiance (0-1), codes de raison, et niveaux techniques
- Logique principale :
  1. Detection de la phase d'accumulation via compression de range
  2. Verification du sweep (break de range) et retour dans range
  3. Detection d'expansion via deplacement significatif et breakout
  4. Calcul de score basé sur les phases completes
- Dependances internes : pandas, numpy, _atr_wilder, _ensure_ohlcv
- Parametres de tuning :
  - acc_lookback (bars)
  - max_acc_range_pct (compression max)
  - min_sweep_wick_pct (wick min pour sweep)
  - min_displacement_body_pct (corps min pour deplacement)
  - sl_atr_mult (mult pour SL)
  - tp_rr (ratio risque-recompense)
  - score_floor/score_cap (bornes de score)