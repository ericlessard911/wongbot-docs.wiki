# BiasEngine HTF

> **Fichier** : `decision/bias_engine.py`\
> Voir aussi : [[ConfidenceEngine]] · [[Sentinels Overview]] · [[ICT SMC Reference]]

---

## Cascade HTF (4 niveaux)

```mermaid
graph LR
    H4[4h] --> H1[1h]
    H1 --> H30[30m]
    H30 --> H15[15m]
```

**La timeframe supérieure a autorité sur la timeframe inférieure** — principe ICT fondamental.

---

## Sortie

ChampDescription`directionbullish` / `bearish` / `neutralscore`Confidence du biais \[0.0 – 1.0\]`authority`Niveau d'autorité (HTF strong → décision plus ferme)

---

## Pondération des sentinels dans le BiasEngine

SentinelPoids`marketflow_sentinel`**1.0** (maximum)`displacement_sentinel`**0.9**AutresSelon `module_tuning.weight`

Les poids sont stockés dans `module_tuning` et donc ajustables par le feedback loop, dans les bornes définies (cf. [[Invariants 02 Cognitifs]] §5).

---

## Causes possibles de `BIAS_MISSING`

- Sentinels inactifs sur le symbol concerné.
- Cache HTF vide (HTF non encore calculé pour ce cycle).
- Trop de sentinels avec `direction=neutral` (pas d'opinion directionnelle dominante).

Le code de rejet `BIAS_MISSING` apparaît dans `decisions.reason_code` quand la cascade ne peut produire de biais utilisable.

---

## Hook de démarrage

`prewarm_htf_bias_cache()` — pré-charge le cache HTF pour tous les symbols au démarrage du bot, afin que les premiers cycles disposent immédiatement d'un biais HTF.

---

## Invariants respectés

- [[Invariants 01 Structurels]] §10 — HTF &gt; LTF (autorité temporelle).
- [[Invariants 03 Securite]] §1 — fail-closed : `BIAS_MISSING` rejette plutôt que de supposer un biais.
- [[Invariants 08 Sentinels]] §4 — neutralité stricte (`neutral` = abstention).
