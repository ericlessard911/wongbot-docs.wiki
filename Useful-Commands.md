# Commandes utiles

> Voir aussi : [[Developer Guide]] · [[GEM Diagnostic Queries]] · [[Launcher LaunchDash]] · [[Useful Commands|Commandes utiles]]

---

## Opérations bot

> **Démarrage / arrêt** : un script PowerShell pilote l'ensemble (bot principal + dashboards + tunnel public). Modes : démarrage complet, arrêt propre, démarrage local sans tunnel, démarrage API seule.

---

## Surveillance

> **Endpoints d'observation** : documentation Swagger de l'API métier locale, tableau de bord du tunnel ngrok, et logs streaming des services NSSM (`OllamaSentinel`, etc.).

---

## Diagnostics base de données

### Décisions récentes

> **Décisions récentes** : on requête `bot_trading.decisions` filtrée sur la dernière heure pour obtenir symbole, timeframe, direction, code de raison, confiance après coût, RR, et l'indicateur `take_trade`. Trié par décroissance d'ID.

### Santé des sentinels

> **Santé des sentinels** : on agrège `bot_trading.sentinels_tracking` sur les 2 dernières heures par sentinel et statut, avec moyenne du score. Permet de repérer un sentinel qui dérive ou est silencieux.

### Trace du pipeline d'exécution

> **Trace pipeline** : jointure `decisions` ↔ `trades` sur 24h pour retrouver la chaîne décision → trade. Filtre `take_trade = TRUE` pour ne voir que les opportunités validées.

> Plus de requêtes : [[GEM Diagnostic Queries]].

---

## Audit Meta-GEM (Gemini)

> **Audit Gemini** : `tools/gemini_repo_client.py` propose plusieurs commandes — audit d'un fichier unique, audit batch multi-fichiers, audit complet du repo, ou revue d'architecture. Chaque audit produit un finding dans `bot_trading.gem_findings`.

> Détails : [[Gemini Bridge MetaGEM]].

---

## Validation de fichiers

> **py_compile** : après toute modification d'un fichier Python, on lance `py_compile.compile(path, doraise=True)` qui retourne `OK` ou lève `PyCompileError`. Étape obligatoire avant commit selon les conventions du projet.

> Voir [[Coding Conventions]] §7 pour le pattern complet.

---

## Surveillance Wong Brain

> **Commande shell ou requête SQL retirée du wiki public** (propriétaire). Voir le wiki interne `bot-trading.wiki/Useful-Commands.md`.

> Détails : [[Wong Brain Analytics]].

---

## Service Ollama Sentinel

> **Service Ollama** : géré par `nssm` (Non-Sucking Service Manager). Les commandes standards sont `start`, `restart`, `stop`. Logs dans le dossier `logs/` du projet avec `Get-Content -Tail 50 -Wait` pour le suivi temps réel.

> Détails : [[Ollama Sentinel]].
