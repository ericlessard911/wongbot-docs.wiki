# 07 — Invariants des Playbooks

> Voir aussi : [[State of Truth]] · [[Playbooks Overview]] · [[Playbooks Catalog]] · [[PlaybookEngine T3]]

---

## 1. Invariant : Playbooks = logique décisionnelle

Les playbooks définissent :

- les conditions d'entrée,
- les zones structurelles attendues,
- les modèles ICT/SMC ciblés,
- les amplificateurs de confiance,
- les filtres internes.

Ils ne définissent pas :

- la structure (responsabilité du `market_structure`),
- les signaux (responsabilité des sentinels),
- la confluence (responsabilité du `ConfluenceEngine`),
- la validation finale (responsabilité du Guardian).

---

## 2. Invariant : Contrat de sortie

Chaque playbook doit retourner :

- `status`,
- `direction`,
- `entry`,
- `stop_loss`,
- `take_profit`,
- `confidence_modifier`,
- `context`.

Aucun champ ne peut être omis.

---

## 3. Invariant : Pas de side effects

Un playbook ne peut pas :

- écrire dans la base,
- modifier un signal,
- modifier la structure,
- modifier la confluence.

Sa fonction est **pure** : input → output, sans effet sur l'état système.

---

## 4. Invariant : Pas de bypass Guardian

Aucun playbook ne peut :

- forcer une entrée,
- ignorer un gate,
- modifier la décision finale.

---

## 5. Diagramme du rôle des playbooks

```mermaid
graph TD
    C[Confluence] --> P[Playbooks]
    P --> DE[DecisionEngine]
    DE --> G[Guardian]
```

---

## 6. Invariant : Dépendances structurelles obligatoires

Un playbook doit utiliser au moins une des structures suivantes :

- BOS / CHoCH,
- FVG,
- displacement,
- sweep,
- breaker,
- liquidity zones.

Aucun playbook ne peut fonctionner sans contexte structurel.

---

## 7. Invariant : Pas de duplication

Deux playbooks ne peuvent pas :

- implémenter la même logique,
- produire des signaux identiques sur le même contexte,
- se substituer l'un à l'autre.

---

## 8. Invariant : Priorité T3++

Le `PlaybookEngine` T3++ arbitre :

- la priorité entre playbooks candidats,
- la cohérence inter-playbook,
- la compatibilité avec le contexte global.

Aucun playbook ne peut s'auto-prioriser.
