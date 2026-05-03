# Models

## Fonctionnalite

Le module confluence_models.py definit les structures de donnees standard utilisees dans la chaine confluence (input -> traitement -> output). Il fournit des classes pour represente les resultats des modules d'analyse (HelperResult, ModuleResult), les donnees d'entree (ConfluenceInputs), les resultats de scoring (ScoreResult), les resultats de calcul de biais (BiasResult), et le snapshot final (SnapshotResult). Ce module est invoque par le confluence_engine pour structurer les donnees d'entree, par le playbook_engine pour recuperer les resultats des modules, et peut etre utilise en standalone pour des analyses contextuelles.

## Aspects techniques

- Type de module : model
- Inputs : signal_results, context dict, sentinel batch, ConfluenceInputs (donnees brutes et contextuelles)
- Outputs : score, dict, list, decision augmentee, SnapshotResult (structure complete pour stockage)
- Logique principale : 
  - Normalisation des donnees d'entree
  - Traitement par modules helpers et principaux
  - Calcul des scores normalises et des biais
  - Compilation du snapshot final avec versions des modules
  - Serialisation en JSON-safe
- Dependances internes : dataclasses, pandas, typing
- Parametres de tuning : 
  - JSON_FLOAT_PREC = 6
  - CONFLUENCE_WEIGHTS (weight_ict, weight_po3, weight_structure, weight_context)
  - weather_multiplier, phase_multiplier