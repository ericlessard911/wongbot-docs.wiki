# 14 — Invariants de Qualité

> Voir aussi : [[State of Truth]] · [[Coding Conventions]] · [[Developer Guide]]

---

## 1. Invariant : Code déterministe

Le code doit être :

- reproductible,
- stable entre exécutions,
- sans aléatoire dans les chemins décisionnels,
- sans dépendances non contrôlées (versions pinnées).

---

## 2. Invariant : Documentation obligatoire

Chaque module critique doit avoir :

- un header clair (rôle, couche, contraintes),
- un contrat d'entrée explicite,
- un contrat de sortie explicite,
- une description institutionnelle (à quel invariant il répond).

---

## 3. Invariant : Logs non intrusifs

Les logs doivent :

- être lisibles,
- être structurés (timestamp + module + niveau + message),
- ne jamais influencer la logique décisionnelle.

Un log absent ne change pas une décision.

---

## 4. Invariant : Tests obligatoires

Chaque module critique doit avoir :

- des tests unitaires,
- des tests d'intégration sur le contrat d'entrée/sortie,
- des tests de cohérence (résultat identique entre exécutions).

---

## 5. Diagramme qualité

```mermaid
graph TD
    Q1[Tests] --> Q2[Documentation]
    Q2 --> Q3[Audit IA]
    Q3 --> Q4[Validation Humaine]
    Q4 --> Q5[Release]
```

---

## 6. Invariant : Pas de dette technique non tracée

Toute dette technique doit être :

- documentée dans le suivi de projet,
- catégorisée (impact, urgence),
- suivie jusqu'à résolution ou déclassement explicite.

---

## 7. Invariant : Pas de code mort

Aucun module ne peut contenir :

- des variables inutilisées,
- des imports morts,
- des branches inaccessibles.

Le code mort est supprimé, pas commenté.

---

## 8. Invariant : Style institutionnel

Le code doit respecter :

- les conventions du projet (PEP 8 + spécificités WongBot),
- la lisibilité (un module = un rôle),
- la cohérence terminologique (vocabulaire ICT/SMC stable),
- la structure de projet documentée.
