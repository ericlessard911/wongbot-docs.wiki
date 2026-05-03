# Live Monitor

## Fonctionnalite
Module de surveillance en temps réel des signaux de trading (SMC) et des zones de liquidité actives. Il fournit une interface console pour visualiser les opportunités de trading via des indicateurs de confiance et des zones de concentration de liquidité. Invoqué via run_monitor() lors de l'exécution du script.

## Aspects techniques
- Type de module : Orchestrator
- Inputs : Requêtes SQL sur les tables signals et liquidity_pockets
- Outputs : Tableaux console formatés (psql/simple) avec les derniers signaux et zones actives
- Logique principale : Boucle infinie de rafraîchissement (30s) avec affichage de signaux et liquidité active
- Dependances internes : pandas, tabulate, sqlalchemy, utils.db_engine
- Parametres de tuning : non specifie