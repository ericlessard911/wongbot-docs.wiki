# Core Enhanced

## Fonctionnalite
Le module orchestrator_core_enhanced.py est le cerveau central du système de trading, gérant l'exécution événementielle des playbooks et la traçabilité des signaux vers les décisions. Il traite les signaux sentinels, vérifie leur fraîcheur, intègre les données de marché et produit des contextes cognitifs pour les portes de décision. Ce module est invoqué lors de la détection de nouveaux signaux valides via les sentinels, en particulier pour les trades basés sur des événements de prix (BOS, FVG, etc.).

## Aspects techniques
- Type de module : Orchestrator
- Inputs : symboles, horizons temporels, connexion DB, données de marché
- Outputs : données finalisées de trade, contexte cognitif (alignement directionnel, biais HTF)
- Logique principale :
  1. Vérification de la fraîcheur des bougies
  2. Recherche de signaux sentinels non traités
  3. Exécution des playbooks avec amplificateurs SMC/SMT
  4. Construction du contexte cognitif avec biais HTF
  5. Injection des analyses temporelles multi-horizons
- Dependances internes : playbooks, gestion de risque, base de données
- Parametres de tuning :
  - `_DEFAULT_PARAMS` : risque_percent, confiance seuils par horion
  - `params.get()` : lookback_minutes, timeframe_analyses
  - VARIABLES MAJUSCULES : `_NON_DIRECTIONAL_SENTINELS`