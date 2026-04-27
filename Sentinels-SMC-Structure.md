# Sentinels — SMC Structure

> Voir aussi : [[Sentinels Overview]] · [[ICT SMC Reference]] · [[Database Tables Reference]]

---

## Famille

Cette famille de sentinels détecte les éléments de **Smart Money Concepts** : structure, BOS/CHoCH, FVG, sweep, displacement, breaker, mitigation.

---

## `bos_choch_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Détecte BOS et CHoCH par symbol/TF |
| **Inputs** | Pivots de `market_structure`, ATR |
| **Output** | `direction`, `score` (intensité du break), event_type (`BOS` / `CHoCH`) |
| **Persistance** | `sentinels_tracking` + structure utilisée par `market_structure.py` |

## `fvg_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Détecte les FVG (Fair Value Gaps) actifs |
| **Inputs** | 3 candles consécutives |
| **Output** | `direction`, `score`, FVG bounds (`fvg_high`, `fvg_low`, `midpoint`) |
| **Note** | Un FVG sans displacement est marqué mais flaggé `displacement_required` |

## `displacement_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Mesure la force d'une candle impulsive post-sweep ou post-BOS |
| **Mesure** | `body / (ATR × 1.5)` → `displacement_score [0, 1]` |
| **Seuil STRONG** | `score ≥ 0.85` |
| **Poids BiasEngine** | 0.9 |

## `sweep_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Détecte les sweeps de liquidité (BSL/SSL) |
| **Asset class** | **FOREX/MÉTAUX UNIQUEMENT** (désactivé sur crypto) |
| **Output** | `direction`, `sweep_type` (BSL/SSL), prix du sweep, sweep validé/non |

## `liquidity_pockets_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Détecte les pools EQH/EQL (touches ≥ 2, percentile 85/15) |
| **TTL** | 72h |
| **Output** | Liste des pockets actifs avec coordonnées et nombre de touches |

## `ob_mitigation_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Détecte la mitigation des Order Blocks actifs |
| **Inputs** | Liste des OBs en `bot_trading.order_blocks` (mitigated=FALSE) |
| **Output** | OB mitigé + direction du mouvement post-mitigation |

## `market_structure_sentinel`

| Attribut | Détail |
|---|---|
| **Rôle** | Évalue la structure générale (`structural_bias`, swings dominants) |
| **Output** | `bias` global du symbol/TF, swing high/low courants |
| **Note** | Source de vérité pour `direction_hint` du BiasEngine |

---

## Garanties

- **Détection only** — aucun de ces sentinels ne décide d'entrer en position. Cf. [[Invariants 08 Sentinels]] §1.
- **Sortie normalisée** — tous respectent le contrat `(direction, score, confidence, metadata)`.
- **Indépendance** — chaque sentinel lit `candles` + `indicator_engine` + `market_structure` ; aucune dépendance entre sentinels.
- **Fail-closed** — en cas d'erreur, retourne `status='error'` sans corrompre la chaîne.

---

## Tables alimentées par cette famille

| Table | Sentinel(s) |
|---|---|
| `bot_trading.order_blocks` | (peuplée par `market_structure.py`, lue par `ob_mitigation_sentinel`) |
| `bot_trading.fvg_zones` | `fvg_sentinel` |
| `bot_trading.liquidity_sweeps` | `sweep_sentinel` |
| `bot_trading.liquidity_pockets` | `liquidity_pockets_sentinel` |
| `bot_trading.sentinels_tracking` | tous |
