# Sentinels — Volatility / Regime

> Voir aussi : [[Sentinels Overview]] · [[Position Sizing]] · [[Strategies Regime Matrix]]

---

## Famille

Sentinels qui caractérisent le **régime de volatilité** et le **régime de marché**.

---

## `volatility_regime_sentinel`

AttributDétail**Rôle**Classifie le régime de volatilité courant**Régimes**`LOW`, `NORMAL`, `HIGH`, `EXTREME`**Inputs**ATR normalisé, écart-type des returns**Output**`regime` (string), `score` (intensité dans le régime), `confidence`**Impact**Influence le sizing (`vol_multiplier`) et l'activation des stratégies

### Multiplicateurs par régime

Régime`vol_multiplier`LOW1.0NORMAL1.0HIGH0.7EXTREME0.5

## `range_compression_sentinel`

AttributDétail**Rôle**Détecte la compression de range (consolidation pré-breakout)**Output**`compression_ratio` ∈ \[0, 1\] (1 = très compressé), `direction` (neutral typique), `score`**Note**Si `compression_ratio > 0.70` → bloque les FVG triggers (gate `FVG_RANGE_BLOCKED`)

## `regime_classifier`

AttributDétail**Rôle**Classifie le régime de marché global**Régimes**`TREND`, `RANGE`, `TRANSITION`, `VOLATILE_BREAKOUT`**Inputs**ADX, market_structure, volatility_regime, momentum_flow**Output**`regime`, `regime_confidence`, `transition_likelihood`

## `forex_spread_sentinel`

AttributDétail**Rôle**Surveille les spreads forex en temps réel**Output**`spread_pips`, `spread_state` (`normal` / `wide` / `extreme`)**Impact**Si `spread_state == extreme` → bloque les nouvelles entrées sur ce symbol

## `news_sentinel`

AttributDétail**Rôle**Détecte les news high-impact à venir**Inputs**Calendrier économique externe**Output**`next_news_in_minutes`, `news_impact` (`low` / `medium` / `high`)**Impact**Alimente `check_news_blackout` (±15 min propfirm pour high impact)

---

## Régime EXTREME — comportement

Quand `volatility_regime_sentinel` retourne `EXTREME` :

- la majorité des stratégies sont désactivées (cf. [[Strategies Regime Matrix]]),
- le `vol_multiplier` du sizing est divisé par 2,
- les playbooks de continuation sont bloqués,
- le `PreCheckEngine` peut déclencher `safe_mode` selon la sévérité.

---

## Régime LOW — comportement

Quand le marché est en `LOW` volatility :

- les stratégies range-friendly sont privilégiées,
- les SL sont resserrés (multiplicateurs ATR plus faibles),
- les TPs sont rapprochés (pas d'attente de gros mouvements),
- le `cost_drag` est plus pénalisant relativement.

---

## Garanties

- **Pas d'auto-régime par les stratégies** : seul ce sentinel et `regime_classifier` ont autorité sur le régime courant.
- **Stabilité** : les transitions de régime nécessitent une confirmation sur plusieurs cycles pour éviter les flapping.
- **Pas de prédiction** : le régime décrit le présent, jamais le futur attendu.
