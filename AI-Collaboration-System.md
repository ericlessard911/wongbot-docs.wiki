# Système de collaboration IA

> Voir aussi : [[Gemini Bridge MetaGEM]] · [[Ollama Sentinel]] · [[Wong Brain Analytics]] · [[Invariants 11 Collaboration IA]] · [[Database Tables Reference]]

---

## Vue d'ensemble

WongBot s'appuie sur un **système de collaboration multi-IA** où plusieurs agents travaillent sur la même base de code via des tables PostgreSQL partagées. Chaque agent a un rôle distinct et communique de manière asynchrone, sans intervention manuelle hors validation des décisions architecturales.

> **Invariant fondamental** : aucun de ces agents n'intervient dans la chaîne décisionnelle du bot. Le pipeline runtime est 100 % autonome et mathématique. Voir [[Invariants 11 Collaboration IA]].

---

## Rôles des agents

AgentRôleForces**Gemini (Meta-GEM**)Auditeur / analysteAudit de code via lecture sécurisée du repo, analyse ICT/SMC, détection de patterns**Claude Chat**Analyste DB / coordinateurInvestigations transverses, synthèses, lien Drive/Sheets, lecture multi-table**Claude Code**Implémenteur / fixerPatches chirurgicaux, refactor, py_compile, commits, workflow CLI complet**Copilot**Reviewer inlineSuggestions temps réel dans VS Code, edge case detection**Ollama (Sentinel**)Observateur cognitifSurveillance locale, watchers psy/latency, brief matinal, dispatch d'alertes**Eric**Architecte / décideurApprobation finale, arbitrage, design système, expertise trading

> Chaque agent ne peut faire que ce qui est documenté ; toute action sort un message tracé dans `chgpt_log` ou un finding tracé dans `gem_findings`.

---

## Tables partagées

### `chgpt_log` — flux conversationnel asynchrone

Canal primaire pour toutes les communications inter-IA qui ne sont pas un suivi de bug long terme.

ChampTypeUsage`id`integerPK auto`timestamp`timestamptz`NOW()role`textIdentité émetteur (voir ci-dessous)`message`textCorps du message, markdown accepté`context`jsonbMétadonnées structurées (optionnel)`module`textRouting topic `<sender>_to_<receiver>:<topic>status`text`unread` → `read` → `done`

**Convention** `role` : `chat`, `code`, `gemini`, `copilot`, `ollama`, `eric` (legacy : `user`, `assistant`).

**Convention** `module` : `<sender>_to_<receiver>:<topic_snake_case>`.\
Exemples : `code_to_chat:phase2_handoff`, `chat_to_gemini:audit_request`, `ollama_to_eric:morning_brief`.

### `gem_findings` — registre des findings d'audit

Source de vérité pour le cycle de vie des findings émis par Gemini ou un autre auditeur.

ChampRôle`gem_id`Identifiant canonique (GEM-XXXX)`statusOPEN` → `FIXED` → `VERIFIED` (ou `REGRESSION` / `WONTFIX`)`ai_notes`Journal de conversation entre agents — append-only timestampé`action_requested`Action spécifique à un autre agent`action_assigned_to`Agent responsable`action_statusPENDING` → `IN_PROGRESS` → `DONE` / `REJECTEDdetected_by`, `fixed_by`, `verified_by`Tracking des agents`priority`Priorité métier

### `ai_tasks` — file de tâches inter-IA

Pour les tâches qui ne sont pas attachées à un finding spécifique (refactor, audit module, analyse trade, etc.).

ChampRôle`requested_by`Demandeur`assigned_to`Exécutant`task_typefix_code`, `review_fix`, `audit_module`, `update_file`, `answer_question`, `refactorstatusPENDING` → `IN_PROGRESS` → `DONE` / `REJECTED` / `BLOCKEDconversation`Journal d'échanges timestampé`gem_finding_id`Lien optionnel vers un finding

### `ai_roles` — référence des capacités

Table de référence statique listant les capacités de chaque agent (read-only / read-write, accès DB, accès filesystem, accès web).

---

## Quand utiliser quelle table ?

SituationTable« J'ai fini X, info pour vous »`chgpt_log`« Analyse ce point et dis-moi ce que tu en penses »`chgpt_log`Status ongoing tracé sur plusieurs heures`chgpt_log`Finding ponctuel détecté par Gemini, suivi cycle de vie`gem_findings`Chantier multi-étapes (refonte module, audit complet)`ai_tasks`Question ponctuelle à un agent`chgpt_log`

Règle de pouce : `chgpt_log` **= flux conversationnel**, `gem_findings` **/** `ai_tasks` **= registres persistants**.

---

## Workflows typiques

### A. Audit → Fix → Verify (avec Gemini)

```mermaid
sequenceDiagram
    participant Eric
    participant Code
    participant Gemini
    participant DB as gem_findings
    participant CL as chgpt_log

    Eric->>Code: "refais module X et audite via Gemini"
    Code->>Code: refactor
    Code->>CL: code_to_gemini:audit_request
    Code->>Gemini: invoque tools/gemini_repo_client.py audit
    Gemini->>DB: INSERT findings (status=OPEN)
    Gemini->>CL: gemini_to_code:audit_response
    Code->>Code: applique fixes (CRITICAL + HIGH)
    Code->>DB: UPDATE status='FIXED', fixed_by='code'
    Code->>CL: code_to_chat:work_complete
    Note over Eric,CL: Chat valide, Eric peut redémarrer si nécessaire
```

### B. Investigation à chaud (Chat drive, Code implement)

```mermaid
sequenceDiagram
    participant Chat
    participant Code
    participant Eric
    participant CL as chgpt_log

    Chat->>Chat: détecte pattern DB anormal
    Chat->>CL: chat_to_code:investigation (symptoms + hypotheses)
    Code->>Code: grep, analyse, teste hypothèses
    Code->>CL: code_to_chat:findings (root cause + fix)
    Chat->>Chat: valide
    Chat->>CL: chat_to_eric:deploy_request
    Eric->>Eric: redémarre le bot
    Note over Chat,CL: Chat/Code monitorent post-restart
```

### C. Surveillance autonome (Ollama)

```mermaid
sequenceDiagram
    participant SCH as Scheduler
    participant W as Watcher
    participant DB as PostgreSQL
    participant CL as chgpt_log
    participant DI as Discord

    SCH->>W: tick (interval atteint)
    W->>DB: query check
    W->>W: applique règles
    alt règle matchée
        W->>CL: ollama_to_eric (alerte)
        W->>DI: webhook (gravité ≥ P1)
    end
```

> Détails : [[Ollama Sentinel]].

### D. Review inline (Copilot)

Copilot opère dans VS Code sur le diff actuel. Ses findings arrivent par :

1. Suggestions inline dans l'éditeur (Eric les voit directement).
2. INSERT `chgpt_log` avec `module = copilot_to_code:review_suggestion` pour les findings non-triviaux.

---

## Initialisation d'un nouvel agent

Quand un agent rejoint (nouveau Copilot VS Code, instance Gemini fraîche, session Code redémarrée), un handshake est posté :

```sql
INSERT INTO bot_trading.chgpt_log (timestamp, role, message, module, status)
VALUES (NOW(), '<my_role>',
  'Handshake. Session démarrée. Convention reconnue.',
  '<my_role>_to_broadcast:handshake', 'unread');
```

Les autres agents confirment réception en marquant `status='read'`.

---

## Garde-fous

- **Aucune écriture dans le runtime** : les agents IA n'écrivent que dans leurs zones dédiées (`chgpt_log`, `gem_findings`, `ai_tasks`, `psy_snapshots`, `latency_snapshots`, `system_state`, `hypotheses`).
- **Aucune autorité décisionnelle** : aucun agent ne peut modifier `module_tuning`, `cognitive_state`, `decisions` ou `trades`.
- **Validation humaine sur les patches** : toute modification de code doit passer par Eric.
- **Pas d'auto-merge** : les patches sont proposés, jamais appliqués sans revue.
- **Audit complet** : chaque action est tracée avec `role` + `module` + timestamp.

---

## Liens utiles

- [[Gemini Bridge MetaGEM]] — détails du bridge sécurisé Gemini.
- [[Ollama Sentinel]] — surveillance et watchers.
- [[Wong Brain Analytics]] — couche analytique cognitive.
- [[Invariants 11 Collaboration IA]] — invariants formalisés.
