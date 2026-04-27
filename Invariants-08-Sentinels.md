# 08 — Invariants des Sentinels

> Voir aussi : [[State of Truth]] · [[Sentinels Overview]] · [[Sentinels SMC Structure]]

---

## 1. Invariant : Détection uniquement

Les sentinels :

- détectent des phénomènes de marché,
- mesurent leur intensité,
- observent des structures.

Ils ne décident **jamais**.

---

## 2. Invariant : Pas de logique décisionnelle

Un sentinel ne peut pas :

- donner une direction finale,
- influencer un trade directement,
- produire un signal « buy/sell ».

Sa sortie est une **observation structurée**, pas une recommandation.

---

## 3. Invariant : Sortie normalisée

Chaque sentinel doit produire :

- `direction` ∈ {`bullish`, `bearish`, `neutral`},
- `score` ∈ [0.0, 1.0],
- `confidence` ∈ [0.0, 1.0],
- `metadata` (JSONB).

Le contrat est strict — aucun sentinel ne peut omettre l'un de ces champs.

---

## 4. Invariant : Neutralité stricte

`direction = neutral` signifie **abstention**.\
**Score = 0.0**, aucune influence dans la confluence.

Une confidence élevée avec direction neutre n'a aucun effet directionnel.

---

## 5. Diagramme des sentinels

```mermaid
graph TD
    S1[Sentinel A] --> ST[(sentinels_tracking)]
    S2[Sentinel B] --> ST
    S3[Sentinel C] --> ST
    ST --> CONF[Confluence]
```

---

## 6. Invariant : Pas de dépendances circulaires

Un sentinel ne peut pas :

- lire un autre sentinel,
- dépendre d'un playbook,
- dépendre de la confluence.

Chaque sentinel est indépendant et observe directement les données de marché.

---

## 7. Invariant : Pas de données externes non contrôlées

Les sentinels ne peuvent lire que :

- les chandeliers (`candles`),
- les indicateurs internes (`indicator_engine`),
- les données structurelles (`market_structure`).

Aucun appel direct à une source externe non versionnée.

---

## 8. Invariant : Pas de caching non contrôlé

Aucun sentinel ne peut maintenir un état interne persistant entre cycles.\
Chaque exécution part du contexte courant fourni par l'orchestrateur.
