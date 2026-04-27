# Sentinels — Indicateurs techniques

> Voir aussi : [[Sentinels Overview]] · [[Sentinels Patterns]]

---

## Famille

Sentinels basés sur des **indicateurs techniques classiques** (RSI, MACD, ADX, EMA, etc.). Ces sentinels sont sources de signaux secondaires utilisés par la confluence et les playbooks.

---

## `rsi_sentinel`

AttributDétail**Rôle**Détecte les zones overbought (RSI &gt; 70) et oversold (RSI &lt; 30)**Output**`direction` (contrarian si extrême), `score`, `rsi_value`**Note**Alimente le gate `RSI_GATE_2F` (bloque LONG en overbought, SHORT en oversold pour `smc_scalp_intraday`)

## `rsi_divergence_sentinel`

AttributDétail**Rôle**Détecte les divergences RSI (bullish / bearish, regular / hidden)**Output**`direction`, `score`, `divergence_type`

## `macd_sentinel`

AttributDétail**Rôle**Détecte les croisements et histogrammes MACD**Output**`direction` (croisement), `score` (intensité histogramme)

## `adx_sentinel`

AttributDétail**Rôle**Mesure la force du trend**Output**`adx_value`, `trend_strength` (`weak` / `moderate` / `strong` / `very_strong`)**Seuils**&lt; 20 = weak, 20-30 = moderate, 30-50 = strong, &gt; 50 = very strong**Direction**toujours `neutral` (ADX ne donne pas de direction)

## `ema_sentinel`

AttributDétail**Rôle**Détecte les croisements EMA et la position du prix vs EMA**Output**`direction`, `score`, `ema_state` (`above_all` / `below_all` / `crossed`)

## `bollinger_sentinel`

AttributDétail**Rôle**Détecte les touches et breakouts des Bandes de Bollinger**Output**`direction` (contrarian sur touch, directionnel sur breakout), `score`, `band_position`

## `atr_sentinel`

AttributDétail**Rôle**Suit l'ATR et détecte les spikes**Output**`atr_value`, `atr_z_score` (z-score sur fenêtre 20), `atr_spike` (bool)

## `stochastic_sentinel`

AttributDétail**Rôle**Détecte les zones overbought/oversold du Stochastic**Output**`direction` (contrarian), `score`, `stoch_value`

---

## Pondération

Les indicateurs techniques classiques ont des poids modérés dans le `BiasEngine` (typiquement 0.3 à 0.5). Ils servent surtout de **confirmateurs** plutôt que de drivers principaux.

SentinelPoids typique`rsi_sentinel`0.4`rsi_divergence_sentinel`0.5`macd_sentinel`0.4`adx_sentinel`0.0 (neutral, fournit `trend_strength` comme metadata)`ema_sentinel`0.3`bollinger_sentinel`0.3`atr_sentinel`0.0 (neutral, fournit `atr_value`)`stochastic_sentinel`0.3

---

## Indicateur centralisé

Tous ces sentinels lisent leurs valeurs via `indicators/indicator_engine.py` — un calcul centralisé garantit que tous les sentinels et playbooks utilisent les **mêmes valeurs** d'indicateurs sur un cycle donné. Pas de recalcul redondant, pas de divergences entre modules.

---

## Garanties

- **Lecture seule** des indicateurs centralisés (pas de recalcul interne).
- **Symétrie** entre signaux bullish et bearish.
- **Pas de filtre prédictif** — ces sentinels mesurent l'état présent.
