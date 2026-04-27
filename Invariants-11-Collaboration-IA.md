# 11 — Invariants de Collaboration IA (Développement uniquement)

> Voir aussi : [[State of Truth]] · [[AI Collaboration System]] · [[Gemini Bridge MetaGEM]] · [[Ollama Sentinel]]

---

## 1. Invariant fondamental : Aucune IA n'intervient dans les décisions du bot

Les IA présentes dans l'écosystème de développement (Gemini, Claude Chat, Claude Code, Copilot, Ollama) :

- n'influencent pas les signaux,
- n'influencent pas la structure,
- n'influencent pas la confluence,
- n'influencent pas les playbooks,
- n'influencent pas le Guardian,
- n'influencent pas l'exécution.

Le pipeline runtime est **100 % autonome** et **100 % mathématique**.

---

## 2. Rôles autorisés des IA

Les IA sont limitées aux fonctions suivantes :

RôleDescriptionAudit de codeAnalyse statique, détection d'incohérencesDocumentationGénération et mise à jour du wikiPatchesProduction de correctifs soumis à validation humaineConformité structurelleVérification des invariants State of TruthAnalyse des logsDétection de patterns post-tradeTestsGénération de tests unitaires et d'intégrationObservationSurveillance de l'état système (Ollama Sentinel)

Elles ne peuvent **jamais** :

- modifier le comportement runtime,
- injecter des décisions dans le pipeline,
- influencer les poids,
- modifier les données structurelles.

---

## 3. Invariant : Autorité humaine sur les patches

Toute modification proposée par une IA doit être :

- revue par l'opérateur,
- validée par l'opérateur,
- intégrée manuellement (pas d'auto-merge).

Aucune auto-modification du runtime n'est autorisée.

---

## 4. Invariant : Communication asynchrone contrôlée

Les IA communiquent entre elles via des tables PostgreSQL dédiées :

- `gem_findings` — registre des findings d'audit,
- `ai_tasks` — file de tâches inter-IA,
- `chgpt_log` — flux conversationnel multi-agent.

Ces journaux ne sont **pas** lus par le bot pendant le runtime décisionnel.

---

## 5. Diagramme de collaboration IA

```mermaid
graph TD
    G[Gemini Audit] --> F[(gem_findings)]
    CC[Claude Chat] --> CL[(chgpt_log)]
    CD[Claude Code] --> CL
    OL[Ollama Sentinel] --> CL
    P[Copilot Review] --> F
    F --> H[Humain Validation]
    CL --> H
    H --> R[Repo Git]
```

---

## 6. Invariant : Pas d'accès direct au runtime

Les IA ne peuvent pas :

- lire les décisions en cours de calcul,
- modifier les décisions,
- interagir avec le pipeline en temps réel,
- influencer les trades ouverts.

Toute lecture est **post-événement** (après décision persistée ou trade clos).

---

## 7. Invariant : Pas d'autorité cognitive

Les IA ne peuvent pas :

- ajuster les poids dans `module_tuning`,
- modifier `cognitive_state`,
- modifier `therapy_state`,
- déclencher un changement de mode (NORMAL/HOLD/EMERGENCY).

Ces ajustements sont réservés aux modules cognitifs natifs (`NeuralNetworkManager`, `CognitiveCore`, `PsychiatricCore`).

---

## 8. Invariant : Pas d'accès aux brokers

Les IA n'ont aucun accès :

- aux clés API broker,
- aux connecteurs,
- à l'envoi d'ordres,
- à la modification de positions.

---

## 9. Invariant : Transparence totale

Toute action IA doit être :

- journalisée dans la table appropriée,
- traçable jusqu'à son auteur (`role` + `module`),
- explicite (pas d'action implicite ou cachée).
