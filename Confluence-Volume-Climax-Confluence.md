# Volume Climax Confluence

## Fonctionnalite

Le module Volume Climax Confluence évalue les événements de volume climax et génère des impacts pour les systèmes ConfluenceEngine, Guardian, Risk et Exits. Il traite les signaux de climax en analysant des métriques comme le ratio de volume, la durée de sustentation et l'alignement prix. Ce module est invoqué par confluence_engine pour enrichir les signaux, par playbook_engine pour ajuster les décisions, et en mode standalone pour des analyses spécifiques.

## Aspects techniques

- Type de module : engine
- Inputs : signal_results, context dict, batch de sentinels
- Outputs : score, dict d'impacts, décision enrichie
- Logique principale : 
  1. Calcul d'un score basé sur le volume, la durée et l'alignement prix
  2. Intégration des données HTF et du système de mood
  3. Génération d'impacts categorisés (confluence, risque, guardian)
- Dependances internes : sentinels.mood_manager, utils.logger
- Parametres de tuning : 
  - VOL_RATIO_THRESHOLD (volume_ratio)
  - SUSTAINED_BARS_THRESHOLD
  - PRICE_CHANGE_PCT_THRESHOLD
  - CONFIDENCE_SLOPE
  - MOOD_HEALTH_FALLBACK (1.0)
