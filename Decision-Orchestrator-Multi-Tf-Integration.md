# Orchestrator Multi Tf Integration

## Fonctionnalite
Le module orchestre la validation en cascade des signaux sur plusieurs cadres temporels (4H, 1H, 5M). Il intègre les sentiments des différents horizons, vérifie leur cohérence via des gates, et retourne une décision avec la zone d'entrée ou le motif de rejet. Appelé après le core orchestrator et avant le playbook engine pour filtrer les trades.

## Aspects techniques
- Type: Orchestrator
- Inputs: symbol, sentiments multi-TF, prix d'entrée 5M
- Outputs: objet MultiTFOrchestrationResult avec statut, paramètres d'exécution, motifs de rejet
- Logique principale:
  1. Créer les gates pour chaque TF
  2. Valider en cascade (4H → 1H → 5M)
  3. Extraire les paramètres d'exécution si validation réussie
  4. Loguer rejet ou succès dans la DB
- Dependances: MultiTimeframeGates, db_engine, trace_id_manager
- Paramètres de tuning: non specifie