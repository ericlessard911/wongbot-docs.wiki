# State of Truth — Vue d'ensemble

> **Le State of Truth définit l'identité du système WongBot.**\
> Ce sont les règles immuables qui ne changent pas selon les versions, les modules, ou les mises à jour.\
> Toute évolution du code doit respecter ces invariants. Toute violation est un défaut.

> Voir aussi : [[Home]] · [[Architecture Overview]] · [[Cognitive Map]]

---

## Pourquoi un State of Truth ?

WongBot est un système autonome qui prend des décisions de trading avec du capital réel.\
Sans contraintes invariantes, un système évolutif dérive : un module gagne des responsabilités qui ne sont pas les siennes, une couche court-circuite la suivante, un cache se substitue à la base de données, une IA injecte une heuristique dans le runtime.

Le State of Truth empêche cette dérive. Il liste les règles qui **doivent rester vraies à chaque cycle**, quelle que soit l'ampleur du changement.

---

## Les 15 invariants

| # | Domaine | Page | Résumé |
|---|---|---|---|
| 01 | Structure | [[Invariants 01 Structurels]] | Séparation des couches, single source of truth, déterminisme, ICT/SMC fondamentaux |
| 02 | Cognitif | [[Invariants 02 Cognitifs]] | Le feedback ajuste les poids, jamais la logique |
| 03 | Sécurité | [[Invariants 03 Securite]] | Fail-closed, Guardian souverain, SL/TP obligatoires |
| 04 | Données | [[Invariants 04 Donnees]] | PostgreSQL = source unique, atomicité, schéma stable |
| 05 | Propagation | [[Invariants 05 Propagation]] | Flux unidirectionnel, phase obligatoire, displacement requis pour FVG |
| 06 | Confiance | [[Invariants 06 Confiance]] | ConfidenceEngine = single application point, logit model, confidence_after_cost |
| 07 | Playbooks | [[Invariants 07 Playbooks]] | Logique décisionnelle pure, contrat strict, pas de side-effects |
| 08 | Sentinels | [[Invariants 08 Sentinels]] | Détection ≠ décision, sortie normalisée, neutralité stricte |
| 09 | Guardian | [[Invariants 09 Guardian]] | Autorité absolue, fail-closed, gates séquentiels |
| 10 | Exécution | [[Invariants 10 Execution]] | Exécution ≠ décision, validation obligatoire, surveillance des positions |
| 11 | Collaboration IA | [[Invariants 11 Collaboration IA]] | Aucune IA dans les décisions, autorité humaine sur les patches |
| 12 | Feedback | [[Invariants 12 Feedback]] | Feedback post-trade uniquement, ajustements bornés |
| 13 | Architecture | [[Invariants 13 Architecture]] | 8 couches strictes, pas de cross-layer |
| 14 | Qualité | [[Invariants 14 Qualite]] | Code déterministe, tests obligatoires, pas de code mort |
| 15 | Contrats | [[Invariants 15 Contrats]] | Contrats explicites, versionnés, sécurité garantie |

---

## Principes fondateurs (rappel)

### 1. Détection ≠ Décision

Les sentinels observent. Les playbooks proposent. Le Guardian valide. L'exécution transmet. Personne ne porte plusieurs casquettes en même temps.

### 2. Single Application Point pour la confiance

La confiance finale est calculée **une seule fois** par le `ConfidenceEngine` via un logit model. Aucun module ne peut recalculer, surcharger, ou substituer cette valeur.

### 3. Fail-closed par défaut

En cas de doute, le bot ne trade pas. Une donnée manquante, une erreur silencieuse, un contrat violé entraîne un rejet — jamais un passage par défaut.

### 4. PostgreSQL = source of truth unique

Aucun cache, aucun JSON sur disque, aucun état mémoire ne peut servir de référence pour une décision. La base est la mémoire du système.

### 5. Aucune IA dans le runtime décisionnel

Gemini, Claude (Chat et Code), Copilot et Ollama interviennent au développement et à l'observation, jamais dans la chaîne décisionnelle. Le pipeline est 100 % autonome et mathématique.

### 6. ICT/SMC fondamentaux non négociables

HTF > LTF, BOS/CHoCH structurel, displacement requis pour FVG, sweep validant la liquidité, priorité Breaker > Mitigation > FVG. Ces règles ne se modifient pas par module.

---

## Diagramme global

```mermaid
graph TB
    subgraph "L0-L1.5 : Perception"
        SC[System Control]
        S[Sentinels]
        MS[Market Structure]
    end
    subgraph "L2-L3 : Analyse"
        O[Orchestrator]
        DE[Decision Engine]
        CE[ConfidenceEngine]
        PB[Playbooks]
    end
    subgraph "L4 : Validation"
        G[Guardian Gates]
    end
    subgraph "L5 : Action"
        EX[Execution]
        BR[Brokers]
    end
    subgraph "L6-L7 : Apprentissage"
        FB[Feedback Loop]
        DB[(PostgreSQL)]
    end

    SC --> S --> MS --> O --> DE --> CE --> PB --> G --> EX --> BR
    BR --> FB --> DB
    DB -.weights.-> S
    DB -.weights.-> PB
```

---

## Comment utiliser le State of Truth

### Pour le développement

Avant tout changement de code, vérifier qu'aucun invariant n'est violé. Une PR qui contredit un invariant doit être refusée ou doit faire l'objet d'une mise à jour explicite du SoT (révision majeure).

### Pour l'audit

Les IA d'audit (Gemini, Claude, Copilot) consultent le SoT avant tout finding. Un finding qui ne référence pas un invariant ou un comportement attendu est considéré comme bruit.

### Pour le diagnostic

Quand un comportement inattendu apparaît, identifier l'invariant concerné. Cela accélère le diagnostic en réduisant l'espace de recherche.

---

*Le State of Truth est un document vivant : il évolue avec le système, mais chaque révision est tracée et explicite.*
