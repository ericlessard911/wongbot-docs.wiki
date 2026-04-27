# Sentinels — Patterns

> Voir aussi : [[Sentinels Overview]] · [[Sentinels SMC Structure]] · [[Sentinels Technical Indicators]]

---

## Famille

Sentinels qui détectent des **patterns spécifiques** (candlestick, formations, structures complexes).

---

## `fearbar_sentinel`

AttributDétail**Rôle**Détecte les fear bars (capitulation candles : grande candle bearish avec volume élevé et wick inférieur prononcé)**Output**`direction` (typiquement contrarian = bullish après fear bar), `score`, `confidence`**Impact**Alimente `FEARBAR_DISTRIBUTION_VETO` (bloque LONG si fearbar bearish ≥ 0.85 + ema_pinch DISTRIBUTION)

## `greedbar_sentinel`

AttributDétail**Rôle**Symétrique de fearbar — détecte les greed bars (euphorie en sommet)**Output**`direction` (contrarian = bearish), `score`, `confidence`

## `engulfing_sentinel`

AttributDétail**Rôle**Détecte les patterns engulfing (bullish ou bearish)**Output**`direction`, `score` (taille relative de la candle englobante)

## `pinbar_sentinel`

AttributDétail**Rôle**Détecte les pin bars (rejection candles avec wick proéminent)**Output**`direction` (du côté du wick = rejection), `score` (proportion wick/body)

## `doji_sentinel`

AttributDétail**Rôle**Détecte les dojis (indécision)**Output**`direction = neutral`, `score`, `doji_type` (`standard` / `dragonfly` / `gravestone`)**Note**Direction toujours neutral — un doji n'a pas de direction. Score utilisé comme indicateur d'indécision dans la confluence.

## `inside_bar_sentinel`

AttributDétail**Rôle**Détecte les inside bars (compression de range)**Output**`direction = neutral`, `score`, `bar_count` (nombre d'inside bars consécutifs)

## `chart_pattern_sentinel`

AttributDétail**Rôle**Détecte les patterns classiques (double top/bottom, head & shoulders, triangles, flags)**Output**`direction`, `score`, `pattern_type`**Note**Sensibilité ajustable par `module_tuning` ; certains patterns désactivés en régime EXTREME

## `judas_pattern_sentinel`

AttributDétail**Rôle**Détecte les Judas Swings (faux move directionnel à l'ouverture de session)**Output**`direction` (opposite du Judas), `score`, `judas_window` (fenêtre temporelle)**Note**Particulièrement actif en début de session London/NY

---

## Sentinels orientés indécision

Les sentinels comme `doji_sentinel` et `inside_bar_sentinel` produisent toujours `direction = neutral`. Leur valeur n'est pas directionnelle mais informative :

- ils alimentent un score d'**indécision** dans la confluence,
- en régime range, l'indécision peut renforcer la conviction d'un pattern de continuation pré-breakout,
- en régime trend, l'indécision peut signaler un essoufflement.

---

## Pondération

Les patterns ont des poids modérés à élevés dans `BiasEngine`, particulièrement quand alignés avec la structure :

SentinelPoids typique`fearbar_sentinel`0.6`greedbar_sentinel`0.6`engulfing_sentinel`0.5`pinbar_sentinel`0.5`doji_sentinel`0.0 (neutral)`inside_bar_sentinel`0.0 (neutral)`chart_pattern_sentinel`0.4`judas_pattern_sentinel`0.7

---

## Garanties

- **Pas de subjectivité** — chaque pattern a une définition algorithmique stricte (ratios, percentiles, seuils).
- **Confirmation obligatoire** — un pattern n'est validé qu'à la clôture de la candle (pas en temps réel intra-bar).
- **Symétrie** — chaque pattern bullish a son équivalent bearish avec la même méthodologie.
