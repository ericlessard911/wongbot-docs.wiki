# Boucle cognitive et feedback

> Voir aussi : [[Cognitive Map]] · [[Exposure Policy]] · [[Database Tables Reference]] · [[Invariants 12 Feedback]]

---

## Vue d'ensemble

La couche L6 de l'architecture WongBot est la **couche cognitive / feedback** — responsable d'apprendre des outcomes, d'ajuster les poids et de surveiller la santé du système.

```mermaid
graph TD
    TR[(trades)] -->|outcomes| MC[MetaCluster<br/>meta_cluster.py]
    TR -->|outcomes| NNM[NeuralNetworkManager<br/>neural_network_manager.py]
    MC -->|cluster analysis| CC[CognitiveCore<br/>cognitive_core.py]
    NNM -->|weight updates| MT[(module_tuning)]
    CC -->|priority updates| MT
    CC -->|state changes| CS[(cognitive_state)]
    CS -->|read by| PGH[PolicyGateHelper]
    PGH -->|NORMAL/HOLD/EMERGENCY| DE[DecisionEngine]
    TS[TradeShadow<br/>trade_shadow.py] -->|SL/TP monitoring| TR
    PC[PsychiatricCore<br/>psychiatric_core.py] -->|auto-heal| MT
```

---

## Composants

### MetaCluster (`manager/meta_cluster.py`)

AttributDétail**Rôle**Méta-analyse des clusters de trades**Process**Groupe les trades récents par pattern / symbol / régime**Output**Métriques de performance par cluster**Appelé**Phase 6 — `metacluster.process_cycle`

### NeuralNetworkManager (`manager/neural_network_manager.py`)

AttributDétail**Rôle**Boucle de feedback neural pour ajustement des poids**Process**Lit les outcomes des décisions, met à jour les poids des modules**Output**Met à jour `module_tuning` (`weight`, `health_score`, `trust`)**Appelé**Phase 6 — `neural.update_from_cycle`**Versioning**Chaque entraînement produit une nouvelle version ; les versions précédentes restent accessibles indéfiniment

### CognitiveCore (`manager/cognitive_core.py`)

AttributDétail**Rôle**Système de priorité des stratégies**Process**Analyse la performance des stratégies, ajuste les priorités**Output**Met à jour `cognitive_state`**États**`NORMAL` → `REDUCE_RISK` → `HOLD` → `EMERGENCY`**Appelé**Phase 6.5

### TradeShadow (`manager/trade_shadow.py`)

AttributDétail**Rôle**Surveillance des positions ouvertes / SL-TP**Fonctions**Mark-to-market PnL, détection drift SL (par classe d'actif), détection trades stale, application `CONSECUTIVE_SL_COOLDOWN`**Appelé**Phase 6 (Shadow post-pass)

### PsychiatricCore (`psychiatry/psychiatric_core.py`)

AttributDétail**Rôle**Audit santé des modules + auto-heal**Process**Surveille les `health_score` des modules, déclenche un recovery si nécessaire**Output**Met à jour `therapy_state` dans `module_tuning`**Capacité**Peut désactiver et réactiver des modules de manière autonome (dans les bornes de [[Invariants 02 Cognitifs]] §6)

---

## `module_tuning` — système nerveux central

La table `module_tuning` est le **système nerveux central** de WongBot — \~106 paramètres reconfigurables à chaud sans restart.

ColonneRôle`module`Identifiant du module`weight`Pondération courante du module`health_score`Santé opérationnelle (0–100)`lucidity_score`Score de qualité décisionnelle`trust`Niveau de confiance`statusactive` / `disabled` / `observationgold_badge`Flag « module éprouvé »`param_by_regime`Overrides par régime (JSONB)`therapy_state`État de recovery du `PsychiatricCore` (JSONB)

> Détails colonnes : [[Database Tables Reference]].

---

## Cadence du feedback

ComposantFréquencePhaseMetaClusterChaque cyclePhase 6NeuralChaque cyclePhase 6CognitiveCoreChaque cyclePhase 6.5TradeShadowChaque cycle + maintenance (tous les 12 cycles)Phase 6PsychiatricCorePériodique (déclenché par les triggers neural)BackgroundDaily Batch Analysis1×/jourPhase 9

---

## Garde-fous

- **Pas de rétroaction sur la logique** — le feedback ajuste les poids, jamais la logique des sentinels, structure, confluence, playbooks, Guardian ou execution. Voir [[Invariants 02 Cognitifs]] §1.
- **Ajustements bornés** — les poids ne peuvent pas dépasser les bornes définies, ni être forcés à zéro sans justification structurelle.
- **Pas d'apprentissage non supervisé** — aucun modèle ne s'entraîne sans déclencheur explicite.
- **Pas de modification des règles ICT/SMC** — `PsychiatricCore` peut désactiver un module mais pas modifier sa logique.

> Invariants formalisés dans [[Invariants 02 Cognitifs]] et [[Invariants 12 Feedback]].
