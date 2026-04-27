# Couverture des patterns marché

> Voir aussi : [[ICT SMC Reference]] · [[Sentinels Overview]] · [[Playbooks Catalog]]

---

## Vue d'ensemble

WongBot couvre une variété de patterns de marché à travers ses 33+ sentinels et 25+ playbooks. Ce document liste les patterns détectés et leur couverture.

---

## Patterns structurels (ICT/SMC)

PatternSentinels concernésPlaybooks utilisateurs**BOS / CHoCH**`market_structure`, `bos_choch_sentinel`smc_scalp_intraday, judas_swing, momentum_ignition**Order Blocks (mitigation)**`ob_mitigation_sentinel`ote_confluence, ob_retest_playbook**FVG (création + fill)**`fvg_sentinel`, `displacement_sentinel`fvg_playbook, ifvg_continuation**Liquidity Sweep**`sweep_sentinel`, `liquidity_pockets_sentinel`sweep_ifvg_liquidity, judas_swing**Breaker Blocks**(calculés par market_structure)breaker_retest_playbook**Equal Highs / Lows**`liquidity_pockets_sentinel`(intégré dans plusieurs playbooks)

---

## Patterns de momentum

PatternSentinelsDisplacement (impulsion post-sweep)`displacement_sentinel`Momentum continuation`momentum_flow_sentinel`Volume climax`volume_climax_sentinel`Order Flow imbalance`order_flow_sentinel`

## Patterns de volatilité

PatternSentinelsRégime de volatilité (LOW/NORMAL/HIGH/EXTREME)`volatility_regime_sentinel`Range compression / expansion`range_compression_sentinel`EMA pinch / squeeze`ema_pinch_sentinel`ATR spike(calculé par `indicator_engine`)

## Patterns de sentiment

PatternSentinelsFear bar (capitulation candle)`fearbar_sentinel`Greed bar`greedbar_sentinel`FNG (Fear and Greed Index)`fng_sentinel` (asymétrique : fear &lt; 50 = opportunité)

## Patterns d'accumulation / distribution

PatternSentinelsWyckoff phase`cyclemaster_sentinel`, `accumulation_sentinel`Distribution`distribution_sentinel`Smart money flow`smartmoney_sentinel`

## Patterns de session

PatternSentinels / ModulesLondon Kill Zone`forex_session_filter` + `killzone_sentinel`New York Kill ZoneidemAsian SessionidemORB (Opening Range Breakout)`orb_playbook` (forex/métaux uniquement)OPR (Opening Price Reversal)`opr_playbook` (forex/métaux uniquement)

---

## Patterns externes

PatternSourceDXY correlation`dxy_correlation_playbook` (forex)News blackout`news_blackout_gate` (±15 min propfirm)Fundamentals (FNG, on-chain)sentinels dédiés

---

## Patterns non couverts

Certains patterns n'ont pas (encore) de couverture dédiée dans WongBot :

- **Triple Top / Triple Bottom** — non détectés explicitement (intégrés implicitement via swing detection).
- **Gartley / Harmonic patterns** — non détectés.
- **Wolfe Waves** — non détectés.
- **Elliott Waves** — non détectés (philosophie subjective, peu compatible avec un bot déterministe).

> Ces patterns peuvent être ajoutés via de nouveaux sentinels respectant le contrat décrit dans [[Invariants 08 Sentinels]].
