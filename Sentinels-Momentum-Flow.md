# Sentinels — Momentum / Flow

> Voir aussi : [[Sentinels Overview]] · [[Sentinels SMC Structure]]

---

## Famille

Sentinels qui mesurent le **momentum** et le **flow** d'ordres : intensité directionnelle, déséquilibres de volume, climax.

---

## `marketflow_sentinel`

AttributDétail**Rôle**Mesure le flow directionnel global du marché**Output**`direction`, `score` (intensité)**Poids BiasEngine1.0** (maximum) — sentinel le plus pondéré

## `momentum_flow_sentinel`

AttributDétail**Rôle**Détecte le momentum continuation / exhaustion**Inputs**Candles + ADX + volume**Output**`direction`, `score`, `momentum_state` (`continuation` / `exhaustion` / `neutral`)

## `order_flow_sentinel`

AttributDétail**Rôle**Mesure le déséquilibre d'order flow (achats vs ventes agressifs)**Inputs**Tape (si disponible), volume directionnel**Output**`direction`, `score` symétrique \[0, 1\]**Note**La symétrie est garantie : `score(bearish) = 1.0 - score_raw_bullish` (évite biais)

## `volume_climax_sentinel`

AttributDétail**Rôle**Détecte les climax de volume (capitulation ou euphorie)**Inputs**Volume + price action**Output**`direction` (typiquement contrarian), `score`

## `liquidity_flow_sentinel`

AttributDétail**Rôle**Mesure le flux de liquidité (zones où le prix est attiré)**Inputs**Pools EQH/EQL, spread, volume**Output**`direction`, `score`, `target_pocket` (pocket le plus probable comme cible)

## `breakout_sentinel`

AttributDétail**Rôle**Détecte les breakouts de niveaux clés**Output**`direction`, `score`, `level_broken` (niveau cassé), `breakout_type` (`true_breakout` / `false_breakout`)

---

## Pondération dans BiasEngine

Le BiasEngine pondère les sentinels de cette famille selon leur fiabilité historique :

SentinelPoids`marketflow_sentinel`1.0`displacement_sentinel` (cf. SMC)0.9`momentum_flow_sentinel`0.7`order_flow_sentinel`0.6`liquidity_flow_sentinel`0.6`volume_climax_sentinel`0.5 (contrarian — peut être amplifié dans certains régimes)`breakout_sentinel`0.7

> Les poids sont stockés dans `module_tuning` et ajustables par le feedback loop dans des bornes définies (cf. [[Invariants 02 Cognitifs]] §5).

---

## Garanties

- **Symétrie obligatoire** — un sentinel directionnel doit pouvoir produire `bullish` ET `bearish` avec la même méthodologie. Si non, il doit être marqué `pure observer`.
- **Pas de prédiction** — ces sentinels mesurent le flow présent, pas le flow futur.
- **Indépendance** — chaque sentinel calcule sur les mêmes inputs sans se référer aux autres.
