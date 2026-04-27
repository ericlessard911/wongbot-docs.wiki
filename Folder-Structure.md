# Structure des dossiers

> Voir aussi : [[Architecture Layers]] · [[Developer Guide]]

```
R:\Crypto\Script\bot-trading\
│
├── LaunchDash.ps1              ← Lanceur principal (start/stop tout)
├── watcher.py                  ← Point d'entrée du bot (realtime_loop)
├── start-bot.ps1               ← Démarrage du bot (nettoie __pycache__)
├── .env                        ← Credentials brokers (secret)
│
├── api/                        ← API REST FastAPI (port 5051)
│   ├── run_api.py              ← Entry Uvicorn
│   ├── server.py               ← App FastAPI + montage Gemini bridge
│   ├── api_middleware.py       ← LoggingMiddleware
│   ├── internal/
│   │   └── gemini_bridge.py    ← Bridge local sécurisé (lecture seule)
│   ├── routes/                 ← 22 routers de domaine
│   └── services/               ← Services métier API
│
├── webapp/                     ← Interfaces Streamlit
│   ├── management_console.py   ← Console principale (26+ tabs)
│   ├── dashboard.py            ← Dashboard performance (port 8502)
│   ├── tabs/                   ← ~26 tabs individuels
│   └── publish/nginx/          ← nginx.conf + Control Center
│
├── cockpit/                    ← War Room Cockpit (port 8503)
│   ├── streamlit_cockpit_v3.py
│   ├── conflicts_index_engine.py
│   ├── playbook_drift_engine.py
│   └── guardian_suggestions_engine.py
│
├── orchestrator/               ← Moteur de décision
│   ├── orchestrator_core_enhanced.py  ← Actif (event-driven)
│   ├── orchestrator_finalize.py       ← 18 gates de finalisation
│   └── finalize/                       ← Gates contextuels individuels
│
├── decision/                   ← Logique décisionnelle
│   ├── decision_engine.py      ← Contrôleur principal V8
│   ├── confidence_engine.py    ← Modèle logit
│   ├── bias_engine.py          ← Cascade HTF 4h → 1h → 30m → 15m
│   └── policy_gate_helper.py   ← NORMAL / REDUCE_RISK / HOLD / EMERGENCY
│
├── sentinels/                  ← 33+ modules sentinels
├── playbooks/                  ← 25+ playbooks ICT/SMC
├── strategies/                 ← 50+ modules de stratégies
├── connectors/                 ← Connecteurs broker (Bitget, TL, MT5)
├── risk/                       ← WONG ULTRA-SAFE
├── guardian/                   ← Logique de rejet Guardian
├── confluence/                 ← Analyse de confluence (3 piliers)
├── manager/                    ← Couche cognitive / feedback
├── structure/                  ← Analyse de structure marché
├── plan_generator/             ← Génération plan ICT (Entry/SL/TP)
├── indicators/                 ← Calcul des indicateurs techniques
├── execution/                  ← Exécution ordres + EES
├── backtesting/                ← Infrastructure de backtesting
├── psychiatry/                 ← Santé des modules + auto-heal
├── tools/                      ← Outils dev (client Meta-GEM)
├── monitoring/                 ← Surveillance Ollama + Wong Brain
│   ├── sentinel.py             ← Scheduler APScheduler
│   ├── checks.yaml             ← Règles d'observation
│   ├── ollama_client.py        ← Client multi-modèle local
│   ├── watchers/               ← psy_state, latency, sentinel_profile, system_state
│   ├── analysis/               ← funnel, router, clusters, hypothesis, trade_autopsy
│   ├── reports/                ← morning_brief, daily, stats
│   ├── ai_ops/                 ← source_reader, code_audit, triage
│   ├── dispatch/               ← Discord, Sheets, chgpt_log
│   └── migrations/             ← Migrations SQL versionnées
│
├── logs/                       ← Logs par module (*.txt)
├── docs/                       ← Documentation locale (protocoles inter-IA)
└── bot-trading.wiki/           ← Wiki cloné en local (synchronisé GitHub)
```
