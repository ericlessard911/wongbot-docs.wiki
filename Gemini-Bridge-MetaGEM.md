# Gemini Bridge & Meta-GEM — Audit externe

> Voir aussi : [[AI Collaboration System]] · [[GEM Diagnostic Queries]] · [[Invariants 11 Collaboration IA]]

---

## Vue d'ensemble

Le **Gemini Bridge** est une passerelle locale sécurisée qui permet à Google Gemini d'agir comme auditeur externe en lisant le code source réel de WongBot — pas des copies approximatives collées dans une fenêtre de chat.

> En une phrase : Gemini reçoit des yeux sur le code local réel, à travers une porte sécurisée, et un client capable d'orchestrer de vrais audits.

---

## Architecture

```mermaid
graph TD
    CLI[gemini_repo_client.py<br/>CLI locale] --> API[api/server.py<br/>FastAPI :5051]
    API --> H[/internal/gemini/health]
    API --> R[/internal/gemini/read]
    API --> RB[/internal/gemini/read-batch]
    API --> LT[/internal/gemini/list-tree]
    API --> DF[/internal/gemini/debug/full]
    API -->|"auth: X-Bridge-Secret"| GB[api/internal/gemini_bridge.py]
    GB -->|"lecture seule"| FS["R:\Crypto\Script\bot-trading\**"]
```

---

## Composants

FichierRôle`api/server.py`Point d'entrée FastAPI. Charge `.env` et monte le bridge Gemini`api/internal/gemini_bridge.py`Bridge local sécurisé. Endpoints : `health`, `read`, `read-batch`, `list-treetools/gemini_repo_client.py`Client local : lit les fichiers via le bridge, construit les prompts, appelle Gemini

---

## Commandes CLI

CommandeDescription`health`Vérifie l'état du bridge`debug`Diagnostic complet du bridge`tree`Liste les fichiers du repo (lecture sécurisée)`read`Lit un fichier précis`audit`Audit single-file via Gemini (read → prompt → analyse)`audit-batch`Audit multi-fichiers via Gemini`architecture`Revue d'architecture complète via Gemini

---

## Modèle de sécurité

CoucheMécanisme**Auth bridge**`WONGBOT_GEMINI_SECRET` (header HTTP `X-Bridge-Secret`)**API Gemini**`GEMINI_API_KEY` (séparé du secret du bridge)**Scope d'accès**Lecture seule — aucune écriture possible**Réseau**Local uniquement (127.0.0.1), pas d'exposition publique

### Chaîne validée

1. Le serveur FastAPI répond.
2. Le bridge Gemini est monté.
3. Le secret est lu dynamiquement depuis `.env`.
4. Le header `X-Bridge-Secret` est vérifié.
5. Le client Python local interroge le bridge → 200 OK.
6. Gemini reçoit le contenu réel et produit l'audit.

---

## Cas d'usage

### Pour le développement

- **Moins de copier-coller** — Gemini lit les fichiers réels via le bridge.
- **Audits plus fiables** — basés sur du vrai code, pas des extraits incomplets.
- **Moins d'hallucinations** — Gemini lit les dépendances avant de conclure.
- **Workflow debug** — audit module, comparaison multi-module, revue d'architecture.

### Pour le bot (futur)

- Audit automatique du code actif avant activation d'un module.
- Autopsy post-trade : pourquoi un trade a-t-il été pris / aurait-il dû être évité.
- Détection de trades manqués : patterns et confluences non détectés.
- Contrôle cognitif : revue logique + dépendances + module décisionnel.
- Quality guard avant prod : audit Meta-GEM mono / multi / architecture.

---

## Variables d'environnement

VariableDescriptionRequis`WONGBOT_GEMINI_SECRET`Secret auth du bridge (header `X-Bridge-Secret`)Oui`WONGBOT_PROJECT_ROOT`Racine du repo WongBotDéfaut : `R:\Crypto\Script\bot-tradingWONGBOT_GEMINI_BRIDGE_URL`URL locale du bridgeDéfaut : `http://127.0.0.1:5051WONGBOT_GEMINI_MODEL`Modèle Gemini cibleDéfaut : `gemini-2.0-flashGEMINI_API_KEY`Clé API Google GeminiOui (séparé du bridge secret)

---

## Invariants respectés

- [[Invariants 11 Collaboration IA]] §1 — aucune IA n'intervient dans les décisions du bot.
- [[Invariants 11 Collaboration IA]] §6 — pas d'accès direct au runtime ; lecture seule, post-événement.
- [[Invariants 11 Collaboration IA]] §8 — pas d'accès aux brokers ni aux clés API trading.
