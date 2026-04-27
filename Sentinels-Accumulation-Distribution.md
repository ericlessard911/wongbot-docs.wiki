# Sentinels — Accumulation / Distribution

> Voir aussi : [[Sentinels Overview]] · [[ICT SMC Reference]] · [[Sentinels Patterns]]

---

## Famille

Cette famille de sentinels détecte les phases de **Wyckoff** (accumulation, manipulation, distribution) et le smart money flow.

---

## `cyclemaster_sentinel`

AttributDétail**Rôle**Identifie la phase de cycle de marché (Wyckoff)**Phases détectées**`ACCUMULATION`, `MANIPULATION`, `DISTRIBUTION`, `MARKDOWN`, `MARKUP`**Output**`phase`, `phase_confidence`, `phase_age` (cycles depuis le début de phase)**Note**Ce sentinel produit `phase` qui doit être propagé jusqu'aux playbooks (cf. [[Invariants 05 Propagation]] §2)

## `accumulation_sentinel`

AttributDétail**Rôle**Détecte les patterns d'accumulation (compression de range, absorption)**Output**`direction` (peut être bullish ou neutral, jamais bearish — accumulation = pré-bullish), `score`**Note**Marqué comme **pure observer** dans `BiasEngine` — exclu du vote directionnel pour éviter biais

## `distribution_sentinel`

AttributDétail**Rôle**Détecte les patterns de distribution (compression haute, churn de volume)**Output**`direction` (peut être bearish ou neutral), `score`**Note**Symétrique de `accumulation_sentinel`, également pure observer

## `smartmoney_sentinel`

AttributDétail**Rôle**Smart money flow — détecte les déséquilibres d'order flow institutionnel**Inputs**Volume, candles, déséquilibres de spread**Output**`direction`, `score`, `intensity`

## `ema_pinch_sentinel`

AttributDétail**Rôle**Détecte la compression / expansion des EMAs (pinch / squeeze)**Output**`phase` (`compressed` / `expanding` / `divergent`), `direction`, `score`**Note**Phase corrélée avec `cyclemaster_sentinel` : pinch = pré-impulsion

## `transition_detector`

AttributDétail**Rôle**Détecte les transitions entre régimes (range → trend, accumulation → markup)**Output**`transition_type`, `transition_confidence`, `direction_inferred`**State**Émet `STATE_MOMENTUM_FAKE` quand ADX ≥ 35 sans BOS confirmé (alimente `MOMENTUM_FAKE_VETO`)

---

## Pure observers

Certains sentinels de cette famille sont marqués **pure observers** dans `BiasEngine` :

- `accumulation_sentinel`,
- `distribution_sentinel`.

Ils ne votent pas dans la direction finale du biais HTF, mais leur sortie est :

- intégrée dans la confluence,
- utilisée par certains playbooks dédiés (`accum_orderflow`, `judas_swing`),
- consommée par les gates contextuels (`PHASE_MISMATCH_VETO`).

> Cette exclusion évite qu'un sentinel non-symétrique (par exemple un sentinel qui n'émet jamais bearish) ne déforme le biais directionnel.

---

## Garanties

- **Phase obligatoire pour les playbooks phase-dependent** — sans `phase` propagé, ces playbooks renvoient `inactive`.
- **Pas de prédiction temporelle** — ces sentinels décrivent l'état présent, pas un futur attendu.
- **Pas de biais asymétrique non documenté** — tout sentinel non symétrique (qui ne peut produire qu'une direction) est marqué pure observer.
