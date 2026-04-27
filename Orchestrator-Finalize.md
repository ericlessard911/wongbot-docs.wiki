# Orchestrator — Finalize (18 gates)

> **Fichier** : `orchestrator/orchestrator_finalize.py`\
> Voir aussi : [[Pipeline Phases]] · [[Guardian Gates Overview]] · [[Context Gates]] · [[Guardian Final Gate]]

---

## Rôle

`orchestrator_finalize.py` est la **phase de finalisation** du pipeline. Il applique 18 gates séquentiels au candidat de trade produit par les playbooks et persiste la décision finale.

Cette phase contient le **Single Application Point** du `ConfidenceEngine` (Gate#13).

---

## Séquence des 18 gates

#CatégorieRôle1Pre-checkVérification du candidat (champs requis, valeurs valides)2Context — Bearish OBBloque LONG dans une OB bearish active2bContext — Phase mismatchBloque LONG en distribution / SHORT en accumulation2cContext — Fearbar distributionBloque LONG si fearbar bearish + distribution2dContext — Momentum fakeBloque sur ADX élevé sans BOS confirmé2eContext — RSI extrêmesBloque LONG en overbought / SHORT en oversold (playbooks éligibles)3Structure — FVG dans rangeBloque FVG si compression ratio élevé4Structure — FVG sans displacementBloque FVG sans validation displacement5Structure — Risk gate CCMBloque si `continuation_confidence_multiplier` trop faible6Session — Forex hoursBloque hors session active7Session — Friday close guardBloque selon l'heure UTC du vendredi8Mood / CognitiveApplique le state PolicyGateHelper (HOLD / EMERGENCY)9News blackoutBloque ±15 min autour des news high impact (propfirm)10Position — ExistingBloque si position déjà ouverte sur le symbol11Position — LimitsBloque si limite broker atteinte12Position — Directional overexposureBloque si &gt; 4 positions crypto même direction13**ConfidenceEngine.apply()Single Application Point** — calcule `confidence_after_cost`14Cost-dragVérifie l'edge économique (`NO_EDGE_AFTER_COST`)15Slippage — RR kill switchRecalcule RR au prix marché, bloque si dégradé &gt; 15 %16Cooldown — Consecutive SLBloque selon historique SL récent (10/30/90 min)17Symbol exclusivityBloque si symbol verrouillé par une autre stratégie18Final verdict`APPROVED` / `HOLD` / `REJECT` selon la confiance finale

---

## Diagramme

```mermaid
graph TD
    P[Plan Final<br/>du Playbook] --> G1[Gate 1<br/>Pre-check]
    G1 --> G2[Gates 2-2e<br/>Context]
    G2 --> G3[Gates 3-5<br/>Structure]
    G3 --> G6[Gates 6-7<br/>Session]
    G6 --> G8[Gate 8<br/>Mood]
    G8 --> G9[Gate 9<br/>News]
    G9 --> G10[Gates 10-12<br/>Position]
    G10 --> CE[Gate 13<br/>ConfidenceEngine]
    CE --> G14[Gate 14<br/>Cost Drag]
    G14 --> G15[Gate 15<br/>Slippage]
    G15 --> G16[Gate 16<br/>SL Cooldown]
    G16 --> G17[Gate 17<br/>Exclusivity]
    G17 --> G18[Gate 18<br/>Final Verdict]
    G18 -->|APPROVED| EX[Execution]
    G18 -->|HOLD| WAIT[En attente]
    G18 -->|REJECT| LOG[(decisions<br/>take_trade=FALSE)]
```

---

## Court-circuit (short-circuit)

Le **premier rejet** dans la séquence est décisif. Les gates suivants ne sont pas évalués.\
Cela garantit :

- déterminisme du diagnostic (un seul `reason_code` par décision rejetée),
- performance (pas de calcul superflu),
- traçabilité claire dans `decisions.gate_checks`.

---

## Persistance

Chaque décision (acceptée ou rejetée) est persistée avec :

ChampContenu`take_tradeTRUE` ou `FALSEgate_statusprocessed` / `rejected` / `expiredreason_code`Code canonique du rejet (ex: `NO_EDGE_AFTER_COST`, `BIAS_MISSING`)`gate_checks`JSONB des résultats de chaque gate évalué`raw_decision`JSONB complet du contexte (input + output de chaque phase)`confidence_after_cost`Valeur post-coûts du `ConfidenceEngine`

Détails du schéma : [[Database Tables Reference]].

---

## Invariants respectés

- [[Invariants 06 Confiance]] §1 — `ConfidenceEngine.apply()` est appelé exactement une fois (Gate#13).
- [[Invariants 09 Guardian]] §2 — gates séquentiels, non contournables.
- [[Invariants 09 Guardian]] §6 — fail-closed : tout gate qui échoue rejette.
- [[Invariants 03 Securite]] §3 — pas d'exécution sans validation Guardian.
