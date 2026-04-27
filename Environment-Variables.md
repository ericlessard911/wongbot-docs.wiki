# Variables d'environnement

> Voir aussi : [[Stack Technique]] · [[Launcher LaunchDash]] · [[Developer Guide]]

---

## API et ports

| Variable | Description | Défaut | Production |
|---|---|---|---|
| `WONGBOT_API_PORT` | Port du serveur API | 8000 | **5051** |
| `WONGBOT_API_HOST` | Host de l'API | 127.0.0.1 | — |
| `WONGBOT_API_TIMEOUT` | Timeout requêtes (sec) | 30 | — |
| `WONGBOT_MAX_RETRIES` | Retry sur échec | 3 | — |
| `WONGBOT_SQL_API_PORT` | Wrapper API SQL | 5050 | — |

## Interfaces Streamlit

| Variable | Description | Défaut | Production |
|---|---|---|---|
| `WONGBOT_CONSOLE_PORT` | Management Console | 8502 | **8501** |
| `WONGBOT_DASHBOARD_PORT` | Dashboard | 8502 | — |

## Base de données

| Variable | Description | Défaut |
|---|---|---|
| `WEBAPP_DB_POOL_SIZE` | Pool SQLAlchemy | 10 |
| `WEBAPP_DB_MAX_OVERFLOW` | Overflow max | 20 |
| `WEBAPP_DB_ECHO` | Log requêtes SQL | false |

## Logging API

| Variable | Description | Défaut |
|---|---|---|
| `WONG_API_LOG_DIR` | Dossier logs API | `logs/api/` |
| `WONG_API_CONSOLE_LEVEL` | Niveau console | INFO |
| `WONG_API_FILE_LEVEL` | Niveau fichier | DEBUG |

## Webapp UI

| Variable | Description | Défaut |
|---|---|---|
| `WEBAPP_CYCLE_LIMIT` | Cycles fetched | 50 |
| `WEBAPP_CYCLE_CACHE_TTL` | Cache TTL (sec) | 30 |
| `WEBAPP_TRADE_JOURNAL_ROWS` | Lignes journal | 100 |
| `WEBAPP_PERFORMANCE_DAYS` | Lookback performance (jours) | 30 |
| `WEBAPP_STARTING_CAPITAL` | Capital de départ ($) | 5000 |

## Gemini Bridge & Meta-GEM

| Variable | Description | Requis |
|---|---|---|
| `WONGBOT_GEMINI_SECRET` | Secret auth bridge (header `X-Bridge-Secret`) | Oui |
| `WONGBOT_PROJECT_ROOT` | Racine du repo WongBot | Défaut : `R:\Crypto\Script\bot-trading` |
| `WONGBOT_GEMINI_BRIDGE_URL` | URL locale du bridge | Défaut : `http://127.0.0.1:5051` |
| `WONGBOT_GEMINI_MODEL` | Modèle Gemini cible | Défaut : `gemini-2.0-flash` |
| `GEMINI_API_KEY` | Clé API Google Gemini | Oui (séparé du bridge secret) |

## Ollama / Wong Brain

| Variable | Description | Défaut |
|---|---|---|
| `OLLAMA_HOST` | URL Ollama local | `http://127.0.0.1:11434` |
| `OLLAMA_ALERT_MODEL` | Modèle alertes courtes | `llama3:8b` |
| `OLLAMA_REPORT_MODEL` | Modèle rapports rédigés | `deepseek-r1:8b` |
| `OLLAMA_FALLBACK_MODEL` | Modèle de fallback | `gemma3:4b` |
| `WONG_BRAIN_LOG_DIR` | Dossier logs Wong Brain | `R:\Crypto\Script\logs` |

## Discord (dispatch Ollama Sentinel)

| Variable | Description | Requis |
|---|---|---|
| `DISCORD_WEBHOOK_URL` | Webhook pour alertes | Oui (sinon Ollama Sentinel skip Discord) |
| `DISCORD_WEBHOOK_BRIEF` | Webhook spécifique brief matinal | Optionnel |

---

## Fichiers de secrets (non versionnés)

| Fichier | Contenu |
|---|---|
| `.env` | Credentials brokers + secrets Gemini + Ollama |
| `github-token.env` | Token GitHub |
| `ngrok config` | `C:\Users\denie\AppData\Local\ngrok\ngrok.yml` |

> Tous les fichiers `.env*` doivent être listés dans `.gitignore`. Aucun secret ne doit être commité.

---

## Validation au démarrage

Le bot vérifie la présence des variables critiques au boot :

- `WONGBOT_GEMINI_SECRET` (obligatoire pour le bridge),
- `GEMINI_API_KEY` (obligatoire si le bridge est utilisé),
- credentials brokers selon les connecteurs activés.

Si une variable critique est absente → fail-closed (le bot ne démarre pas).
