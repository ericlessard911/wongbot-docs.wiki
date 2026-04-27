# 04 — Invariants de Données

> Voir aussi : [[State of Truth]] · [[Database Schema]] · [[Database Tables Reference]]

---

## 1. PostgreSQL = Source of Truth

Toutes les données critiques doivent être :

- écrites dans PostgreSQL,
- lues depuis PostgreSQL,
- versionnées,
- traçables.

Aucune donnée critique n'existe ailleurs : ni en mémoire, ni en JSON sur disque, ni en cache externe.

---

## 2. Invariant : Atomicité

Chaque écriture doit être :

- atomique (transaction unique),
- transactionnelle (rollback en cas d'erreur),
- vérifiable (clé primaire + traçabilité temporelle).

---

## 3. Invariant : Pas d'état en mémoire

Aucun module ne peut maintenir :

- un cache non contrôlé,
- un état persistant local,
- une mémoire parallèle aux tables.

Les caches autorisés (HTF bias, candles) ont une durée de vie explicite et sont reconstruits depuis la DB.

---

## 4. Invariant : Schéma stable

Les tables critiques :

- `decisions`,
- `trades`,
- `sentinels_tracking`,
- `module_tuning`,
- `cognitive_state`,
- `psy_snapshots`,
- `system_state`

ne peuvent pas changer sans migration formelle versionnée dans `monitoring/migrations/`.

---

## 5. Diagramme des flux de données

```mermaid
graph TD
    S[Sentinels] --> ST[(sentinels_tracking)]
    DE[DecisionEngine] --> D[(decisions)]
    EX[Execution] --> T[(trades)]
    FB[Feedback Loop] --> MT[(module_tuning)]
    OL[Ollama Sentinel] --> SS[(system_state)]
    OL --> PS[(psy_snapshots)]
```

---

## 6. Invariant : Logs non décisionnels

Les logs :

- ne participent pas aux décisions,
- ne modifient pas la logique,
- ne remplacent pas les tables.

Toute information utilisée par la chaîne décisionnelle doit transiter par PostgreSQL.

---

## 7. Invariant : Pas de données orphelines

Toute donnée doit :

- avoir une clé primaire,
- être liée à un cycle (`cycle_number`) ou à un parent (FK),
- être traçable jusqu'à sa source.
