# Modèle de confiance — 3 piliers

> Voir aussi : [[ConfidenceEngine]] · [[Sentinels Overview]] · [[Playbooks Overview]]

---

Chaque score de confiance est construit à partir de **3 piliers indépendants**. Ces piliers alimentent `orchestrator_finalize.py` via des impacts déclarés (`add_impact`).

```mermaid
graph LR
    subgraph "Pilier 1 (35-45%)"
        CA[Confluence Analysis]
    end
    subgraph "Pilier 2 (30-40%)"
        PB[Playbook Strategies]
    end
    subgraph "Pilier 3 (20-25%)"
        SM[SMC Matrix Sentinels]
    end
    CA --> CE[ConfidenceEngine<br/>Logit Model]
    PB --> CE
    SM --> CE
    CE --> FP[Final Confidence<br/>p ∈ 0.25 - 0.95]
```

---

## Pilier 1 — Confluence Analysis (poids 35–45 %)

AttributDétail**Source**`decision/confluence_engine.py`**Inputs**Sorties des sentinels, market structure, biais HTF**Process**Agrège les signaux directionnels multi-source en un score de biais cohérent**Output**`confluence_score` (0.0–1.0) + label de biais

## Pilier 2 — Playbook Strategies (poids 30–40 %)

AttributDétail**Source**`playbooks/playbook_engine.py` (arbitre T3++)**Inputs**Contexte de confluence, signaux des stratégies, contexte des sentinels**Process**Évalue les playbooks candidats, score chacun, sélectionne le meilleur**Output**`plan_final` avec entry/SL/TP + confidence playbook

## Pilier 3 — SMC Matrix Sentinels (poids 20–25 %)

AttributDétail**Source**`sentinels/sentinel_orchestrator.py`**Inputs**Données des chandeliers par symbol/TF**Process**33+ sentinels votent sur direction/phase**Output**Résultats agrégés par sentinel en `sentinel_score`

---

> ⚠️ Les 3 piliers ne sont **pas additionnés directement**. Ils alimentent le `ConfidenceEngine` via des impacts déclarés (`add_impact`). La confiance finale est une **somme logit unique**.\
> Voir [[ConfidenceEngine]] et [[Invariants 06 Confiance]].
