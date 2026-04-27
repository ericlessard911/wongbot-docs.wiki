# Interfaces web

> Voir aussi : [[Launcher LaunchDash]] · [[Nginx Ngrok]] · [[Stack Technique]]

---

## Vue d'ensemble

WongBot expose 3 interfaces Streamlit + 1 API REST FastAPI, accessibles localement et optionnellement via ngrok.

| Interface | Port | URL locale | Description |
|---|---|---|---|
| **Management Console** | 8501 | http://localhost:8501 | Console principale (26+ tabs) |
| **Performance Dashboard** | 8502 | http://localhost:8502 | Performance temps réel |
| **War Room Cockpit** | 8503 | http://localhost:8503 | Cockpit de pilotage opérationnel |
| **API REST** | 5051 | http://localhost:5051 | API + Swagger (`/docs`) |

> Tunnel ngrok optionnel sur :8080 (reverse proxy nginx) pour accès distant.

---

## Management Console

**Fichier** : `webapp/management_console.py`

Interface principale d'observation et de configuration :

- **Cycles & Decisions** — historique cycle par cycle, decisions filtrées par symbol/TF.
- **Trades** — journal des trades, performance, drawdown.
- **Sentinels** — état de chaque sentinel, distribution direction, trends.
- **Playbooks** — performance par playbook, dérive, ratio take_trade.
- **Guardian** — état Guardian, lucidity, stress, mood.
- **Module Tuning** — édition des paramètres des modules (avec preview impact).
- **Cognitive State** — état cognitif courant et historique.
- **Wong Brain** — derniers `psy_snapshots`, drift de latence, hypothèses actives.
- **Logs viewer** — lecture des logs par module avec filtres.

> 26+ tabs au total, organisés par couche fonctionnelle.

---

## Performance Dashboard

**Fichier** : `webapp/dashboard.py`

Dashboard temps réel orienté trading :

- Equity curve en temps réel.
- PnL quotidien, hebdomadaire, mensuel.
- Win rate, RR moyen, profit factor.
- Heatmap par symbol, par playbook, par session.
- Distribution des `reason_code` de rejet.

---

## War Room Cockpit

**Fichier** : `cockpit/streamlit_cockpit_v3.py`

Cockpit de pilotage pour les sessions de trading actives :

- Vue temps réel du pipeline en cours.
- Conflicts index (`conflicts_index_engine.py`).
- Playbook drift (`playbook_drift_engine.py`).
- Guardian suggestions (`guardian_suggestions_engine.py`).
- Vue priorisée des actions opérateur recommandées.

---

## API REST FastAPI

**Fichier** : `api/server.py`

22 routers de domaine, exposés sous `/api/v1/*` :

- `/decisions` — recherche, filtre, détails de décisions.
- `/trades` — historique des trades, performance.
- `/sentinels` — état et historique des sentinels.
- `/playbooks` — métriques par playbook.
- `/guardian` — état Guardian.
- `/system_state` — clé-valeur Wong Brain.
- `/internal/gemini/*` — bridge sécurisé pour Gemini (lecture seule du repo).

**Documentation Swagger** : http://localhost:5051/docs

---

## Authentification

- Les interfaces locales (8501, 8502, 8503) ne sont **pas** authentifiées par défaut — elles sont conçues pour un usage local.
- L'API expose `WONGBOT_API_KEY` optionnel pour authentifier les endpoints sensibles.
- Le bridge Gemini exige un header `X-Bridge-Secret` (`WONGBOT_GEMINI_SECRET`).
- Quand exposé via ngrok, ajouter une couche d'auth nginx (basic auth ou IP allowlist).

> Cf. [[Nginx Ngrok]] pour la configuration de l'exposition publique.
