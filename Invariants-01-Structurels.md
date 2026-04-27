# 01 — Invariants Structurels

> Cette page fait partie du **State of Truth** : règles immuables qui définissent l'identité du système WongBot.\
> Voir aussi : [[State of Truth]] · [[Architecture Overview]] · [[Cognitive Map]]

---

## 1. Rôle du State of Truth

Ce document définit les **règles structurelles immuables** du système WongBot.\
Ces invariants ne changent pas selon les versions, les modules ou les mises à jour.

Ils définissent :

- les limites du système,
- les responsabilités de chaque couche,
- les contrats d'entrée/sortie,
- les règles ICT/SMC fondamentales,
- les principes de séparation des rôles.

---

## 2. Invariant fondamental : Autorité mathématique autonome

WongBot est un **système décisionnel autonome**, basé sur :

- ses sentinels,
- sa market structure,
- sa confluence,
- ses playbooks,
- son Guardian,
- son ConfidenceEngine,
- son ExecutionEligibilityEngine,
- son feedback loop.

> **Aucune IA ne participe aux décisions.**\
> **Aucun humain ne force les décisions.**

---

## 3. Invariant : Séparation stricte des couches

```mermaid
graph TD
    S[Sentinels] --> C[Confluence]
    C --> P[Playbooks]
    P --> G[Guardian]
    G --> E[Execution]
    E --> F[Feedback Loop]
    F -->|weights| S
```

Chaque couche :

- lit uniquement les données autorisées,
- écrit uniquement dans ses zones autorisées,
- ne saute jamais une couche,
- ne modifie jamais la logique d'une autre couche.

---

## 4. Invariant : Détection ≠ Décision

Les sentinels :

- détectent,
- mesurent,
- observent.

Ils ne décident jamais.

Les décisions proviennent exclusivement :

- des playbooks,
- du DecisionEngine,
- du Guardian.

---

## 5. Invariant : Neutralité structurelle

Toute valeur `neutral` signifie :

- abstention,
- score = 0.0,
- aucune influence.

Aucune interprétation « faible bullish/bearish » n'est autorisée.

---

## 6. Invariant : Single Source of Truth

La base PostgreSQL est la source de vérité unique pour :

- les signaux,
- les décisions,
- les trades,
- les poids,
- les états cognitifs.

Aucun module ne peut maintenir un état parallèle.

---

## 7. Invariant : Pas de double comptage

Aucun signal, aucune mesure, aucune confluence ne peut être comptée deux fois.

---

## 8. Invariant : Pas d'effet rétroactif

Aucune décision ne peut modifier :

- les signaux,
- la structure,
- la confluence.

Le pipeline est strictement unidirectionnel.

---

## 9. Invariant : Déterminisme

À données identiques, WongBot doit produire :

- les mêmes signaux,
- la même confluence,
- la même décision,
- la même exécution.

Aucune source d'aléatoire n'est autorisée dans la chaîne décisionnelle.

---

## 10. Invariant : ICT/SMC fondamentaux

- **HTF > LTF** — autorité temporelle de la timeframe supérieure
- **BOS / CHoCH** définissent la structure
- **Displacement** valide les FVG
- **Sweep** valide les zones de liquidité
- **Breaker > Mitigation > FVG** en priorité structurelle

Ces règles ne peuvent pas être modifiées par un module.
