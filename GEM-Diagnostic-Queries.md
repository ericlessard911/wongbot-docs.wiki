# Requêtes de diagnostic GEM

> Voir aussi : [[Database Schema]] · [[Database Tables Reference]] · [[Gemini Bridge MetaGEM]]

> Cette page rassemble les requêtes SQL utiles pour le diagnostic du système.\
> Toutes les tables sont préfixées `bot_trading.` selon les conventions de [[Coding Conventions]].

---

## Rejets récents par raison

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Santé des sentinels (dernière heure)

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Décisions notées (24h)

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Trace d'exécution du pipeline

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Distribution directionnelle (détection de biais LONG/SHORT)

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Performance par playbook (30 jours)

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## État cognitif récent

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Drift de latence du cycle

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Mémoire système clé-valeur

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Hypothèses actives

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Backlog inter-IA (chgpt_log)

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

## Findings d'audit ouverts

> **Requête SQL retirée du wiki public.** Cette section est documentée en prose dans le wiki interne (`bot-trading.wiki/GEM-Diagnostic-Queries.md`).

---

## Conseils d'utilisation

- `raw_decision` est `text` — utiliser `::jsonb` pour les opérations JSON :

  ```sql
  SELECT raw_decision::jsonb -> 'rr_ratio' FROM bot_trading.decisions WHERE id = 12345;
  ```
- Les colonnes des chandeliers (`candles`) sont entre guillemets et capitalisées : `"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"`.
- Toujours préciser un `INTERVAL` pour borner les requêtes lourdes (sentinels_tracking, audit_pattern_tracking).
- Préférer `NULLIF(count(*), 0)` au lieu de `count(*)` dans les divisions pour éviter `division by zero`.
