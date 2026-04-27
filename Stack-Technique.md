# Stack technique

> Voir aussi : [[Environment Variables]] · [[Developer Guide]] · [[Folder Structure]]

---

## Stack principal

ComposantVersionRôle**Python**3.12.7Interpréteur principal du bot**PostgreSQL**17.6Base de données — source of truth**psycopg2**2.9.10Driver DB**SQLAlchemy**2.0.43ORM (avec `pool_pre_ping=True`)**APScheduler**dernièreScheduler du `monitoring/sentinel.py`**FastAPI**dernièreAPI REST (port 5051)**Streamlit**dernièreWebapp et Cockpit**nginx**local WindowsReverse proxy + Control Center**ngrok**localTunnel HTTP public optionnel**Ollama**localLLMs Ollama pour Wong Brain

---

## Modèles Ollama

ModèleTâche`llama3:8b`Alertes courtes, classification rapide`deepseek-r1:8b`Rapports rédigés, autopsies, narratives`gemma3:4b`Fallback si modèle principal indisponible

> Les modèles tournent en local — pas de coût API par appel et pas de fuite de données.

---

## Brokers et connecteurs

BrokerLib PythonBitgetREST + WebSocket (lib personnalisée)TradeLocker (HERO-FX)RESTMetaTrader 5 (FTMO)`MetaTrader5` Python libMetaTrader 5 (HERO-FX)`MetaTrader5` Python lib

> Détails : [[Broker Connectors]].

---

## Système d'exploitation

- **Production** : Windows 10/11 x64.
- **Dépendances Windows-spécifiques** : MT5 Python lib (Windows uniquement), services Windows via `nssm` pour Ollama Sentinel et autres processus longs.

---

## Environnement de développement

- **IDE** : VS Code (avec Copilot pour la review inline).
- **Shell** : PowerShell 7.x.
- **Python venv** : `uv` pour la gestion des dépendances et des venvs.
- **Git** : repo principal + repo wiki cloné en local pour édition.

---

## API REST (port 5051)

L'API FastAPI expose :

- 22 routers de domaine (decisions, trades, sentinels, playbooks, etc.).
- Le bridge Gemini sécurisé (`/internal/gemini/*`).
- La documentation Swagger : `http://localhost:5051/docs`.

---

## Webapps

WebappPortURLManagement Console8501<http://localhost:8501>Performance Dashboard8502<http://localhost:8502>War Room Cockpit8503<http://localhost:8503>

> Détails : [[Web Interfaces]].

---

## Logs

- **Logs par module** : `R:\Crypto\Script\logs\*.log`, `*.txt`.
- **API logs** : `R:\Crypto\Script\bot-trading\logs\api\api_server.log`.
- **Logs Ollama Sentinel** : `R:\Crypto\Script\logs\ollama_sentinel.log`.

---

## Déploiement et services

- **Bot** : démarré via `LaunchDash.ps1` ou `start-bot.ps1`.
- **Ollama Sentinel** : service Windows via `nssm`.
- **Ollama** : service Windows local.
- **PostgreSQL** : service Windows local.
