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

```python
"""
<NomModule> — Rôle institutionnel.

Couche : L<N> <NomCouche>
Inputs : <description des inputs>
Outputs : <description des outputs>
Side-effects : <tables écrites, ou "none">
Dépendances : <modules amont>
Contraintes : <invariants respectés>
"""
```

Exemple :

```python
"""
ConfidenceEngine — calcule la confiance finale via logit model.

Couche : L3 Decision Logic
Inputs : confluence_score, playbook_confidence, sentinel_aggregate
Outputs : confidence_after_cost (float), confidence_breakdown (dict)
Side-effects : aucune (calcul pur)
Dépendances : cost_drag_calculator
Contraintes : Single Application Point — appelé une seule fois par cycle.
              Voir [[Invariants 06 Confiance]].
"""
```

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

```python
# Stdlib
from __future__ import annotations
import json
import logging
from typing import Any, Optional

# Tiers
import psycopg2
from sqlalchemy import create_engine

# Internes (chemins absolus depuis la racine du repo)
from monitoring.watchers.db_query import execute_query
from decision.confidence_engine import ConfidenceEngine
```

### Logging

Utiliser `logging.getLogger(__name__)` plutôt que `print`. Niveaux :

- `DEBUG` — détails de calcul, désactivé en prod,
- `INFO` — événements significatifs (cycle complet, décision prise),
- `WARNING` — situation inattendue mais récupérable,
- `ERROR` — échec d'un module, fail-closed déclenché,
- `CRITICAL` — défaillance système, intervention requise.

### Gestion d'erreurs

```python
# OK : fail-closed explicite
try:
    result = compute_something()
except Exception as e:
    logger.error("compute_something failed: %s", e)
    return None  # fail-closed

# PAS OK : silent fallback
try:
    result = compute_something()
except Exception:
    result = 0  # masque l'erreur, viole fail-closed
```

### Type hints

Obligatoires pour les signatures publiques :

```python
def compute_confidence(
    score: float,
    cost_drag: float,
    direction: str,
) -> Optional[dict[str, Any]]:
    ...
```

---

## 6. Règles SQL

- Tables toujours préfixées : `bot_trading.decisions`, jamais juste `decisions`.
- Colonnes candles entre guillemets et capitalisées : `"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"`.
- Pas de `SELECT *` en production — colonnes explicites.
- Paramètres préparés (`%s` ou SQLAlchemy `:param`), jamais f-strings sur input non contrôlé.
- `raw_decision` est un `text` — caster en `::jsonb` avant `->`/`#>`.

```sql
-- OK
SELECT id, symbol, take_trade, confidence
FROM bot_trading.decisions
WHERE symbol = %s AND timestamp > NOW() - INTERVAL '24 hours';

-- OK (extraction JSONB)
SELECT raw_decision::jsonb -> 'rr_ratio' AS planned_rr
FROM bot_trading.decisions
WHERE id = %s;
```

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
