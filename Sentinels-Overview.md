# Sentinels — Vue d'ensemble

> **Dossier** : `sentinels/`\
> Voir aussi : [[Sentinels SMC Structure]] · [[Sentinels Momentum Flow]] · [[Sentinels Volatility Regime]] · [[Sentinels Patterns]] · [[Invariants 08 Sentinels]]

---

## Rôle

Un **sentinel** est un module qui observe le marché et produit une observation structurée :

- une `direction` (`bullish` / `bearish` / `neutral`),
- un `score` (intensité dans [0.0, 1.0]),
- une `confidence` (fiabilité de l'observation [0.0, 1.0]),
- un `metadata` (JSONB libre).

> Un sentinel **ne décide jamais**. Sa sortie est une donnée structurée pour la couche de confluence et les playbooks. Voir [[Invariants 08 Sentinels]].

---

## Inventaire (33+ sentinels)

WongBot dispose de plus de 33 sentinels organisés en familles :

| Famille | Pages |
|---|---|
| **SMC / Structure** | [[Sentinels SMC Structure]] |
| **Accumulation / Distribution** | [[Sentinels Accumulation Distribution]] |
| **Momentum / Flow** | [[Sentinels Momentum Flow]] |
| **Volatility / Regime** | [[Sentinels Volatility Regime]] |
| **Indicateurs techniques** | [[Sentinels Technical Indicators]] |
| **Patterns** | [[Sentinels Patterns]] |
| **Corrélation / Externes** | [[Sentinels Correlation External]] |

---

## Contrat de sortie

Chaque sentinel doit produire :

```python
{
    "status": "ok" | "skipped" | "error",
    "direction": "bullish" | "bearish" | "neutral",
    "score": float,        # [0.0, 1.0]
    "confidence": float,   # [0.0, 1.0]
    "phase": Optional[str],
    "metadata": dict,       # JSONB libre
}
```

### Persistance

Seuls les sentinels avec `status='ok'` sont écrits dans `bot_trading.sentinels_tracking`. Les `skipped` et `error` sont logués mais pas persistés.

| Colonne | Contenu |
|---|---|
| `symbol`, `timeframe`, `sentinel`, `cycle_number` | Identité |
| `direction`, `score`, `confidence`, `phase` | Sortie |
| `data` | metadata JSONB |
| `linked_decision_id` | FK décision (renseignée post-traitement) |
| `processed_by_playbook` | Nom du playbook qui a consommé ce signal |
| `processed_at` | Timestamp de consommation |

---

## Neutralité stricte

`direction = neutral` signifie **abstention** :

- `score` = 0.0,
- pas de vote directionnel dans la confluence,
- la `confidence` reste informative mais n'a aucun effet directionnel.

> Cf. [[Invariants 08 Sentinels]] §4.

---

## Pondération

Chaque sentinel a un poids dans la table `module_tuning` :

- `weight` ∈ [0.0, 1.0],
- ajusté par le feedback loop dans des bornes définies (cf. [[Invariants 02 Cognitifs]] §5),
- utilisé par `BiasEngine` et `ConfluenceEngine`.

Les sentinels avec `weight = 0` sont chargés mais leur sortie est ignorée (mode observation).

---

## Indépendance

Un sentinel ne peut pas :

- lire un autre sentinel,
- dépendre d'un playbook,
- dépendre de la confluence.

Chaque sentinel observe directement les données de marché (`candles`, `indicator_engine`, `market_structure`). Cf. [[Invariants 08 Sentinels]] §6.

---

## Cycle d'exécution

```mermaid
graph TD
    SO[SentinelOrchestrator] -->|parallel| S1[Sentinel A]
    SO -->|parallel| S2[Sentinel B]
    SO -->|parallel| S3[Sentinel C]
    S1 --> ST[(sentinels_tracking)]
    S2 --> ST
    S3 --> ST
    ST --> CONF[ConfluenceEngine]
```

Tous les sentinels sont lancés en parallèle pour un couple `(symbol, timeframe)` donné par le `SentinelOrchestrator`. Les résultats sont collectés et persistés avant le passage à la phase de confluence.
