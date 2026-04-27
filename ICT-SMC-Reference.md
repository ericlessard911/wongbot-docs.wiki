# ICT / SMC — Référence des concepts

> Voir aussi : [[EntrySelector Models]] · [[SL TP Cost Construction]] · [[Sentinels SMC Structure]] · [[Glossary]]

---

## Market Structure

### BOS (Break of Structure)

- **Définition** : breakout d'un pivot confirmé **dans** le sens de la tendance.
- **Signal** : continuation de tendance.
- **Event** : `BOS`.
- **Pivot** : swing high/low confirmé (`strength = 3 candles` par défaut).
- **Confirmation** : pivot N valide uniquement à N + strength.

### CHoCH (Change of Character)

- **Définition** : breakout d'un pivot confirmé dans le sens **opposé**.
- **Signal** : reversal potentiel.
- **Event** : `CHoCH`.

### MSS (Market Structure Shift)

- Équivalent à CHoCH dans le contexte des playbooks WongBot.
- Requis pour le modèle `Sweep_FVG_MSS` (tier 30).

---

## Zones de price delivery

### OB (Order Block)

- **Définition** : dernière candle opposée avant une impulsion englobante.
- **Zone** : **body** de la candle (pas la wick) — règle ICT critique.
- **Bullish OB** : dernière candle bearish avant impulsion bullish.
- **Bearish OB** : dernière candle bullish avant impulsion bearish.
- **Table DB** : `bot_trading.order_blocks`.
- **Règle d'entrée** : ligne proximale de l'OB (pas le midpoint).

### Breaker Block

- **Définition** : un OB « cassé » (le prix a traversé la zone) devient un Breaker.
- **Flip de direction** : Bullish OB traversé → Bearish Breaker.
- **TTL** : 5m=6h | 1h=48h | 4h=7d | 1d=30d | 1w=90d.

### FVG (Fair Value Gap / Imbalance)

- **Définition** : gap entre 3 candles consécutives (candle i-2 et i sans overlap).
- **Bullish** : `low[i] > high[i-2]`.
- **Bearish** : `high[i] < low[i-2]`.
- **CE (Consequent Encroachment)** : midpoint du FVG = zone d'entrée précise.
- **Table DB** : `bot_trading.fvg_zones`.

### IFVG (Inverse FVG)

- FVG invalidé (traversé) qui devient une zone de rejection.
- Utilisé par `sweep_ifvg_liquidity_playbook`.

---

## Liquidity

ConceptDescription**BSL** (Buy-Side Liquidity)Stops LONG au-dessus des pivot highs. Cible ICT : sweep BSL → reversal SHORT**SSL** (Sell-Side Liquidity)Stops SHORT en dessous des pivot lows. Cible ICT : sweep SSL → reversal LONG**EQH** (Equal Highs)Cluster de highs au même niveau → BSL évidente**EQL** (Equal Lows)Cluster de lows au même niveau → SSL évidente**PDH / PDL**Previous Day High / Low — niveaux de référence intraday

## OTE (Optimal Trade Entry)

- Zone après un BOS / CHoCH valide.
- Fibonacci 61.8 % – 79 % du leg.
- EntrySelector tier 15.

## PO3 (Power of Three / AMD)

- **Accumulation → Manipulation (Judas Swing) → Distribution**.
- Implémentation : `strategies/po3_strategy.py`.
- Aligné avec les phases de `CycleMasterSentinel`.

## Displacement

- Candle impulsive forte post-sweep (confirme l'intention institutionnelle).
- Mesure : `body / (ATR × 1.5)` → `displacement_score [0, 1]`.
- Seuil WongBot : `score ≥ 0.85` = STRONG.
- Poids dans `BiasEngine` : 0.9.
- **Requis pour valider un FVG** (cf. [[Invariants 05 Propagation]] §4).

---

## Sessions ICT / Kill Zones

SessionHeure (UTC)Caractéristiques**London Kill Zone**08:00 – 11:00Meilleure liquidité**New York Kill Zone**13:00 – 16:00Volume élevé**Chevauchement L/NY**13:00 – 16:00Volatilité maximale**Asian Session**00:00 – 08:00Liquidité faible, spreads larges

---

## Règles ICT critiques dans WongBot

1. **Entrée** : ligne proximale de l'OB (pas le midpoint).
2. **Autorité** : la HTF a toujours autorité sur la LTF.
3. **Zone OB** : body de la candle (pas wicks).
4. **Pivot confirmé** : seulement à N + strength candles (délai).
5. **FVG sans displacement** : interdit (fail-closed).
6. **Sweep sans validation** : ignoré (pas de signal directionnel induit).

> Ces règles sont formalisées dans [[Invariants 01 Structurels]] §10.
