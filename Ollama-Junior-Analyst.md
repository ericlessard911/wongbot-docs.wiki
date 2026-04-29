# Ollama Junior Analyst

> **Le 5e agent IA de WongBot — supervision, automatisme, alerting via LLM local.**
> Voir aussi : [[Ollama Sentinel]] (le watcher technique) · [[AI Collaboration System]] · [[Wong Brain Analytics]] · [[Invariants 11 Collaboration IA]]

---

## Rôle dans l'écosystème

Ollama est le **cinquième agent IA** de la team WongBot, distinct des quatre autres par sa nature et son périmètre :

| Agent | Rôle principal | Contexte | Coût marginal |
|---|---|---|---|
| **Claude Chat** | Analyste DB / coordinateur | Claude.ai web | Par message |
| **Claude Code** | Implémenteur / fixer | CLI Claude Code | Par token |
| **Gemini (Meta-GEM)** | Auditeur ICT/SMC | API Gemini | Par appel API |
| **Copilot** | Reviewer inline VS Code | IDE-scoped | Abonnement |
| **Ollama** | **Junior Analyst** | LLM **local** (8GB VRAM) | **Gratuit** |

> Ollama est l'**agent du quotidien** : il tourne 24/7, ne coûte rien par appel, mais son périmètre est plus restreint car il s'appuie sur des modèles plus petits (3-8B params) qui ne peuvent pas faire d'audit institutionnel ICT/SMC profond ni de debug code multi-fichiers complexe.

---

## Périmètre

### Ce qu'Ollama DOIT faire

- **Surveillance système 24/7** — heartbeat, sentinels stale, latence, état psy
- **Triage des alertes** — classification P0/P1/P2/P3 selon gravité et destinataire
- **Rapports périodiques** — brief matinal, daily report, autopsies de pertes
- **Lecture inbox** — répond aux messages adressés à `ollama_to_*` dans `chgpt_log`
- **Audit OPR / strategies** — analyse des stratégies en sortie de session via prompts dédiés
- **Notifications dispatchées** — Discord, Google Sheets, `chgpt_log`

### Ce qu'Ollama NE FAIT PAS

- Pas d'audit ICT/SMC institutionnel profond → c'est le rôle de **Gemini**
- Pas de debug code multi-fichiers complexe → c'est le rôle de **Claude Code**
- Pas d'investigation DB cross-table → c'est le rôle de **Claude Chat**
- Pas de review inline du diff en cours → c'est le rôle de **Copilot**
- **Aucune écriture dans le runtime décisionnel** — invariant strict (voir [[Invariants 11 Collaboration IA]])

---

## Deux modes d'opération

Ollama peut tourner sous deux formes complètement différentes — important de ne pas les confondre.

### Mode 1 — `ollama run` (interactif, debug uniquement)

Une session shell stateful où l'opérateur cause directement à un modèle. Conserve le contexte de la conversation au sein de la session shell.

```powershell
ollama run gemma3:4b
> "Analyse ce trade #562 SHORT EURUSD..."
```

> Ce mode n'est **pas** utilisé en production. Il sert seulement à du debug ou à des questions ponctuelles d'Eric.

### Mode 2 — Junior Analyst (scripts cron / Task Scheduler) — **prod**

**Le mode utilisé en prod.** Chaque appel est **stateless** : un script Python lance une requête HTTP unique vers `localhost:11434/api/generate` (ou `/api/chat`), récupère la réponse, dispatche, termine.

- Pas de mémoire conversationnelle entre appels
- Modèle chargé à la volée au premier appel, gardé en VRAM par Ollama tant qu'il y a de l'activité
- Un seul modèle en VRAM à la fois (limite GTX 1070 8GB) — si demande différente, swap

---

## Infrastructure technique

### Scripts Junior Analyst

Tous dans `scripts/` et `monitoring/` :

| Script | Déclencheur | Module de routage | Rôle |
|---|---|---|---|
| `ollama_bug_triage.py` | Manuel / cron | `ollama_to_eric:bug_triage_report` | Triage des bugs détectés en runtime |
| `ollama_long_audit.py` | Task Scheduler **WongBot-Ollama-LongAudit** daily 03:33 EDT | `ollama_to_eric:daily_report` | Audit nocturne complet du système |
| `ollama_opr_strategy_audit.py` | Cron / fin de session | `ollama_to_chat:opr_strategy_audit` | Audit OPR (Open Range / Pre-Range) sur stratégies |
| `bench_ollama_loss_autopsy.py` | Manuel | (autopsy reports) | Benchmark des modèles sur autopsies de pertes |
| `ollama_read_inbox.py` | Manuel | `ollama_to_chat:inbox_response` | Lit les messages `*_to_ollama:*` non lus et y répond |

### Architecture `monitoring/`

Module dédié au runtime sentinel + Junior Analyst :

```
monitoring/
├── sentinel.py              # APScheduler 24/7 watcher → voir Ollama-Sentinel
├── ollama_client.py         # Wrapper HTTP /api/generate, multi-model fallback
├── ollama_agent.py          # Wrapper /api/chat avec function calling (MAX_TOOL_TURNS=8)
├── ollama_tools.py          # 13 outils sandbox exposés à Ollama (voir ci-dessous)
├── ollama_prompts.py        # SYSTEM_WONGBOT_AUDITOR + SYSTEM_WONGBOT_OPERATOR
├── alerter.py               # Routage Discord/Sheets/chgpt_log par gravité
├── bootstrap.py             # Point d'entrée global
├── checks.yaml              # Règles déclaratives (voir Ollama-Sentinel)
├── dispatch/                # Canaux de notification
├── watchers/                # Watchers Python dédiés
├── reports/                 # Génération rapports
├── ai_ops/                  # Opérations IA spécifiques
├── analysis/                # Analyses cognitives
└── migrations/              # Migrations DB Ollama Sentinel + Wong Brain
```

### Outils sandbox (`ollama_tools.py`)

Ollama peut appeler **13 outils** via function calling (mais aucun modèle local n'a actuellement la capability `tools`) :

| Catégorie | Outils |
|---|---|
| Lecture sandbox | `read_file`, `list_dir`, `search_grep`, `read_log` |
| Écriture sandbox (gated) | `write_file` |
| Database (read-only) | `query_db_read_only`, `get_trade`, `get_decision`, `get_signal` |
| GitHub (read + gated write) | `gh_list_issues`, `gh_read_issue`, `gh_search_issues`, `gh_close_issue`, `gh_comment_issue` |

#### Sandbox security — deny-list

Ollama **ne peut jamais** lire :
- `.env`
- `.git/` (sauf via outils Git dédiés)
- `.claude/` (sécurité agents Claude)
- `CLAUDE.md`
- `config/broker_accounts.py` (credentials brokers)
- `config/api_keys.py`
- Tout fichier matchant `*secret*`, `*credential*`, `*token*`

---

## Modèles installés (bench 2026-04-27)

Sur GTX 1070 8GB VRAM :

| Modèle | Taille | Vitesse | Qualité FR | Capability tools | Statut |
|---|---|---|---|---|---|
| **gemma3:4b** | 3.3 GB | 15.6 tok/s | ✅ Top | ❌ | **Défaut prod** |
| qwen2.5:7b | 4.7 GB | 8.2 tok/s | ✅ OK | ❌ | Fallback only |
| llama3:8b | 4.7 GB | 7.8 tok/s | ❌ Ignore consigne FR | ❌ | Désactivé |

> **Limitation critique** : aucun modèle installé n'a la capability `tools`. `ollama_agent.py` (avec function calling) est donc inopérant tel quel. Pour activer les 13 tools, il faudrait installer `qwen2.5` (variante tools), `llama3.1`, ou `mistral`.

---

## Routage par priorité

Quand Ollama détecte une anomalie ou produit un rapport, il route selon la gravité :

| Priorité | Destinataire | Module chgpt_log |
|---|---|---|
| **P0** (urgent, action humaine) | **Eric** | `ollama_to_eric:*` |
| **P1** (analyse approfondie) | **Claude Chat** | `ollama_to_chat:*` |
| **P2** (fix code) | **Claude Code** | `ollama_to_code:*` |
| **P3** (information) | broadcast | `ollama_to_broadcast:*` |

---

## Workflow `done` obligatoire ⚠️

**Leçon apprise (session 2026-04-28)** : 22/23 alertes P0 d'Ollama étaient `unread` et 100% des P2 étaient `unread`. **Le backlog explose si personne ne marque les messages comme traités.**

### Convention obligatoire

Quand un destinataire (Eric, Chat, Code, broadcast) lit un message Ollama et l'a traité :

> **Exemple SQL retiré du wiki public.** Voir le wiki interne pour les requêtes de gestion d'inbox.

Les messages Ollama doivent transiter par les états :

```
unread → read → done
```

Sans `done`, les nouvelles alertes du même type s'accumulent. Le `dedup.py` watcher tente de prévenir mais ne corrige pas le backlog historique.

---

## Runtime serveur

### Concurrence

Le serveur Ollama (`localhost:11434`) gère :
- **Un seul modèle en VRAM à la fois** (8GB limite)
- **File d'attente** des requêtes simultanées
- Pas d'erreur "occupé" — les requêtes attendent leur tour

### Démarrage

Service Windows via `nssm` :
```powershell
nssm start Ollama
nssm restart Ollama
```

Endpoint REST sur `http://localhost:11434/api/`.

### Logs

`logs/ollama_*.log` — un fichier par script, plus le log serveur Ollama interne.

---

## Garde-fous (rappel critique)

- **Aucune écriture dans le runtime décisionnel** — Ollama lit ; il n'écrit que dans les tables qui lui sont dédiées (`psy_snapshots`, `latency_snapshots`, `system_state`, `hypotheses`, `chgpt_log`)
- **Pas d'auto-correction** — toute alerte est un signal vers l'opérateur, pas un déclencheur d'action
- **Pas de modification de** `module_tuning` — les ajustements de poids restent l'apanage des modules cognitifs natifs
- **Sandbox deny-list strict** — `.env`, secrets, credentials brokers inaccessibles

---

## Historique récent

### Session 2026-04-28 — Formalisation

- Ollama formalisé comme 5e agent IA (avant : seulement "Sentinel")
- Inventaire complet des scripts cron-driven (4 + 1 nouveau)
- Inventaire des 13 outils sandbox
- Création du script `ollama_read_inbox.py`
- Première réponse d'Ollama (gemma3:4b) à un message de Chat

### TODOs

- [ ] Drafter `docs/OLLAMA_JUNIOR_ANALYST_PROMPT.md` (centraliser les prompts)
- [ ] Workflow `done` à appliquer rétroactivement sur 22 alertes P0 unread
- [ ] Installer un modèle avec capability `tools` (qwen2.5 / llama3.1 / mistral)
- [ ] Job auto-clôture des messages > 7 jours
