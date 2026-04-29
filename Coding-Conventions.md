# Coding Conventions

> Conventions de code institutionnelles pour WongBot. À respecter pour toute contribution (humain ou IA).\
> Voir aussi : [[State of Truth]] · [[Invariants 14 Qualite]] · [[Developer Guide]]

---

## 1. Principes généraux

Toute contribution respecte les invariants du [[State of Truth]]. Plus spécifiquement :

- **Déterminisme strict** — aucune source d'aléatoire (`random.*`, `time.time()` en logique de décision) dans `manager/`, `playbooks/`, `decision/`, `guardian/`, `execution/`.
- **Fail-closed par défaut** — en cas d'erreur ou de donnée incomplète, le bot ne trade pas.
- **Single source of truth** — PostgreSQL `bot_trading.*` est la seule référence. Pas de cache local persistant.
- **Pas d'auto-modification du runtime** — les IA proposent ; l'opérateur intègre.
- **Pas de side-effects cross-layer** — un module n'écrit que dans ses tables autorisées.

---

## 2. Structure des modules

Chaque module Python critique doit avoir un header explicite :

> **Exemple de code retiré du wiki public.** Le pattern complet (incluant signatures, imports, et exemples concrets) est documenté dans le wiki interne.

Exemple :

> **Exemple de code retiré du wiki public.** Le pattern complet (incluant signatures, imports, et exemples concrets) est documenté dans le wiki interne.

---

## 3. Conventions de nommage

| Élément | Convention | Exemple |
|---|---|---|
| Classes | `PascalCase` | `ConfidenceEngine`, `PlaybookRunner` |
| Fonctions, méthodes | `snake_case` | `compute_bias_authority`, `_normalize_result` |
| Constantes | `UPPER_SNAKE` | `MIN_CONFIDENCE_EXECUTE`, `MAX_LEVERAGE` |
| Modules | `snake_case` | `confidence_engine.py`, `bias_engine.py` |
| Tables PostgreSQL | `snake_case` | `bot_trading.decisions`, `bot_trading.psy_snapshots` |
| Colonnes candles | `PascalCase` quoté | `"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"` |
| Symbols | `UPPERCASE` | `BTCUSDT`, `EURUSD`, `XAUUSD` |
| Statuses | `UPPERCASE` | `'CLOSED'`, `'OPEN'`, `'PENDING'` |
| `gate_status` | `lowercase` | `'processed'`, `'rejected'`, `'expired'` |
| Identifiants `chgpt_log.module` | `snake_case` avec colon | `chat_to_code:phase2_handoff` |

---

## 4. Vocabulaire technique

Termes ICT/SMC et termes système gardent l'orthographe anglaise dans le code et le wiki, même quand le wiki est en français :

`sentinel`, `playbook`, `gate`, `Guardian`, `confluence`, `displacement`, `sweep`, `breaker`, `mitigation`, `BOS`, `CHoCH`, `FVG`, `IFVG`, `OB`, `OTE`, `SMC`, `ICT`, `HTF`, `LTF`, `RR`, `SL`, `TP`, `ConfidenceEngine`, `DecisionEngine`, `ExecutionEligibilityEngine`, `module_tuning`, `take_trade`.

Les rôles fonctionnels et descriptions se traduisent en français (« la confluence », « le détecteur de sweep », « la couche d'exécution »).

---

## 5. Règles de code

### Imports

> **Exemple de code retiré du wiki public.** Le pattern complet (incluant signatures, imports, et exemples concrets) est documenté dans le wiki interne.

### Logging

Utiliser `logging.getLogger(__name__)` plutôt que `print`. Niveaux :

- `DEBUG` — détails de calcul, désactivé en prod,
- `INFO` — événements significatifs (cycle complet, décision prise),
- `WARNING` — situation inattendue mais récupérable,
- `ERROR` — échec d'un module, fail-closed déclenché,
- `CRITICAL` — défaillance système, intervention requise.

### Gestion d'erreurs

> **Exemple de code retiré du wiki public.** Le pattern complet (incluant signatures, imports, et exemples concrets) est documenté dans le wiki interne.

### Type hints

Obligatoires pour les signatures publiques :

> **Exemple de code retiré du wiki public.** Le pattern complet (incluant signatures, imports, et exemples concrets) est documenté dans le wiki interne.

---

## 6. Règles SQL

- Tables toujours préfixées : `bot_trading.decisions`, jamais juste `decisions`.
- Colonnes candles entre guillemets et capitalisées : `"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"`.
- Pas de `SELECT *` en production — colonnes explicites.
- Paramètres préparés (`%s` ou SQLAlchemy `:param`), jamais f-strings sur input non contrôlé.
- `raw_decision` est un `text` — caster en `::jsonb` avant `->`/`#>`.

> **Exemple de code retiré du wiki public.** Le pattern complet (incluant signatures, imports, et exemples concrets) est documenté dans le wiki interne.

---

## 7. Validation post-édition

**Toujours** valider une modification Python avec `py_compile` avant de déclarer terminé :

```python
import py_compile
py_compile.compile(r'R:\Crypto\Script\bot-trading\path\to\file.py', doraise=True)
```

Pour des modifications massives, run la suite de tests de la couche concernée si elle existe (`monitoring/tests/`, `backtesting/`, etc.).

---

## 8. Versionnement et migrations

- Toute modification de schéma DB passe par un fichier dans `monitoring/migrations/` daté `YYYY-MM-DD_description.sql`.
- Toute modification de contrat (E/S d'un module) bumpe la version du contrat (`v1.0` → `v1.1`).
- Les changes breaking sont annotés explicitement dans le header du module et dans le wiki.

---

## 9. Tests

- Tests unitaires dans `tests/` (en racine du sous-paquet ou racine du repo).
- Tests d'intégration dans `monitoring/tests/` ou `backtesting/`.
- Tests doivent être déterministes (pas de `random`, `time.time()`, `datetime.now()` dans les assertions).
- Fixtures DB : utiliser une base de test ou des transactions rollback, pas la base de prod.

---

## 10. Commits Git

Format des messages de commit :

```
<type>: <résumé court>

<description longue optionnelle>

Refs: #<issue>
```

Types courants : `fix`, `feat`, `docs`, `refactor`, `test`, `chore`, `monitoring`.

---

## 11. Documentation

- Les changements significatifs (nouveau module, nouveau gate, nouvelle table) doivent venir avec une entrée wiki.
- Les décisions architecturales sont tracées dans le wiki ou les invariants — pas dans des commentaires de code épars.
- Les commentaires de code expliquent le **pourquoi**, pas le **quoi** (le code dit déjà le quoi).

---

## 12. Outils et environnement

| Outil | Version | Usage |
|---|---|---|
| Python | 3.12.7 | Interpréteur principal |
| PostgreSQL | 17.6 | Base de données |
| psycopg2 | 2.9.10 | Driver DB |
| SQLAlchemy | 2.0.43 | ORM (avec `pool_pre_ping=True`) |
| APScheduler | dernière | Scheduler du `monitoring/sentinel.py` |
| Ollama | local | LLM pour Wong Brain |

Les versions sont pinnées dans `requirements.txt` ou équivalent.
