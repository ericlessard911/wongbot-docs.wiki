# Sentinels — Corrélation / Externes

> Voir aussi : [[Sentinels Overview]] · [[Brokers]]

---

## Famille

Sentinels qui consomment des **données externes** ou des **corrélations cross-symbol** : DXY, Fear & Greed Index, on-chain, funding rates, open interest.

---

## `dxy_correlation_sentinel`

AttributDétail**Rôle**Mesure la corrélation entre le DXY et la paire forex courante**Asset classFOREX UNIQUEMENT** (ignoré sur crypto)**Output**`direction` (inversée pour XXXUSD, alignée pour USDXXX), `score` (force de la corrélation)**Note**Si DXY indisponible → `status='skipped'`, pas de signal

## `fng_sentinel` — Fear & Greed Index

AttributDétail**Rôle**Lit le Fear & Greed Index (crypto)**Asymétrie**`fear < 50` = opportunité (bullish), `greed > 50` = pénalité (bearish)**Output**`direction`, `score` (intensité), `fng_value`**Source**API externe avec cache (TTL 1h)

## `funding_rate_sentinel`

AttributDétail**Rôle**Mesure les funding rates sur perpetuals**Asset classCRYPTO UNIQUEMENTOutput**`direction` (contrarian sur funding extrême), `score`, `funding_rate`**Note**Funding très positif = LONG sur-pondéré → biais bearish potentiel

## `open_interest_sentinel`

AttributDétail**Rôle**Mesure les variations d'Open Interest**Asset classCRYPTO UNIQUEMENTOutput**`oi_change_pct`, `oi_z_score`, `direction` (selon contexte prix vs OI)**Logique**Prix up + OI up = momentum confirmation ; Prix up + OI down = short squeeze

## `correlation_matrix_sentinel`

AttributDétail**Rôle**Calcule la matrice de corrélation entre symbols actifs**Output**`correlated_pairs`, `inverse_correlated_pairs`**Usage**Évite l'over-exposition à des positions corrélées (alimente `DIRECTIONAL_OVEREXPOSURE`)

## `news_sentiment_sentinel`

AttributDétail**Rôle**Lit le sentiment de news macro (sources externes)**Output**`sentiment` (`bullish` / `bearish` / `neutral`), `score`, `top_keywords`**Note**Source externe (par exemple MT Newswires) — TTL court (15 min)

---

## Données externes — fiabilité

Les sentinels externes ont des contraintes spécifiques :

- **Cache obligatoire** : pas d'appel API à chaque cycle.
- **TTL explicite** : chaque source a une durée de vie de cache (1h pour FNG, 15 min pour news, 5 min pour DXY).
- **Fallback fail-closed** : si la source est indisponible, le sentinel renvoie `status='skipped'` et aucun signal n'est produit (cf. [[Invariants 03 Securite]] §1).
- **Pas d'écriture** : ces sentinels ne modifient jamais les sources externes ; lecture seule strict.

---

## Pondération

SentinelPoids typiqueAsset class`dxy_correlation_sentinel`0.7Forex`fng_sentinel`0.4 (bullish), 0.6 (bearish) — asymétriqueCrypto`funding_rate_sentinel`0.5Crypto`open_interest_sentinel`0.5Crypto`correlation_matrix_sentinel`0.0 (neutral, alimente exposure)Toutes`news_sentiment_sentinel`0.3Toutes

---

## Garanties

- **Pas d'écriture sur sources externes** — lecture seule.
- **Fail-closed sur indisponibilité** — pas de fallback inventif.
- **TTL respecté** — pas de bypass du cache.
- **Pas de prédiction** — ces sentinels lisent l'état présent des sources externes, pas un état futur.
