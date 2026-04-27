# Stratégies — Matrice par régime

> Voir aussi : [[Strategies Catalog]] · [[Playbooks Catalog]] · [[Sentinels Volatility Regime]]

---

## Régimes de marché

WongBot classifie l'état du marché en plusieurs régimes :

RégimeCaractéristiquesSource**TREND**Direction marquée, pivots successifs alignés`market_structure` + ADX**RANGE**Compression, oscillations dans une bande`range_compression_sentinel`**TRANSITION**Sortie de range, mouvement directionnel naissant`transition_detector`**VOLATILE_BREAKOUT**Volatilité élevée, breakout récent`volatility_regime_sentinel`**DISTRIBUTION**Phase Wyckoff de distribution`cyclemaster_sentinel`**ACCUMULATION**Phase Wyckoff d'accumulation`cyclemaster_sentinel`

---

## Matrice stratégies × régimes

> ✅ = stratégie active dans ce régime · ⚠️ = active mais avec confidence réduite · ❌ = désactivée

StratégieTRENDRANGETRANSITIONVOLATILEDISTRIB.ACCUM.`bos_continuation_strategy`✅❌⚠️✅❌✅`choch_reversal_strategy`⚠️✅✅✅✅❌`mss_validation_strategy`✅⚠️✅✅✅✅`ob_mitigation_strategy`✅✅✅⚠️✅✅`breaker_flip_strategy`✅❌✅⚠️✅❌`fvg_displacement_strategy`✅❌⚠️✅❌✅`ifvg_rejection_strategy`⚠️✅✅⚠️✅❌`liquidity_sweep_strategy`⚠️✅✅✅✅✅`eqh_eql_target_strategy`✅✅⚠️⚠️⚠️⚠️`displacement_momentum_strategy`✅❌⚠️✅❌✅`breakout_momentum_strategy`✅❌✅✅❌⚠️`divergence_rsi_strategy`⚠️✅⚠️⚠️✅❌`failed_breakout_strategy`❌✅✅✅✅❌`exhaustion_strategy`❌⚠️⚠️✅✅❌`po3_strategy`✅⚠️✅✅✅✅`judas_pattern_strategy`⚠️✅✅✅✅✅`unicorn_strategy`✅❌⚠️✅❌✅`london_killzone_strategy`✅✅✅✅⚠️⚠️`ny_killzone_strategy`✅✅✅✅⚠️⚠️`asian_range_strategy`❌✅⚠️⚠️⚠️⚠️

---

## Logique d'application

À chaque cycle :

1. Le régime courant est calculé par les sentinels.
2. Le `strategy_registry` filtre les stratégies dont `SUPPORTED_REGIMES` inclut le régime courant.
3. Les stratégies actives sont évaluées par les playbooks pertinents.
4. La sortie de chaque stratégie alimente la confluence du playbook.

---

## Cas particuliers

### Régime mixte / incertain

Si le régime n'est pas tranché (transition entre deux régimes), le `confidence_modifier` du playbook est réduit pour refléter l'incertitude. Aucune stratégie n'est forcée d'être désactivée.

### Régime EXTREME

Quand `volatility_regime_sentinel` retourne `EXTREME` :

- la majorité des stratégies sont désactivées,
- seules les stratégies de capitulation/exhaustion peuvent rester actives,
- le sizing est réduit (`vol_multiplier = 0.5`),
- `safe_mode` peut être déclenché par le PreCheckEngine selon la sévérité.

---

## Garde-fous

- **Pas d'auto-régime** : aucune stratégie ne peut décider qu'elle est dans le mauvais régime — c'est l'orchestrateur qui filtre.
- **Pas de duplication régime** : deux stratégies ne peuvent pas couvrir exactement le même couple `(régime, pattern)` — sinon une seule est gardée et l'autre archivée.
- **Évolution traçable** : tout changement dans cette matrice doit être tracé dans le wiki + commit Git.
