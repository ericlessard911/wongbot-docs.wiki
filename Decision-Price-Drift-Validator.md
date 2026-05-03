# Price Drift Validator

## Fonctionnalite

Le module Price Drift Validator valide les écarts de prix entre le broker d'analyse et le broker d'exécution, détectant potentiellement les slippages et les problèmes d'exécution. Il est invoqué lors de la validation des décisions de trading pour évaluer si les écarts de prix sont acceptables en fonction du marché et de la gravité du déplacement.

## Aspects techniques

- Type de module : Validator
- Inputs : symbol, analysis_price, execution_price, market_type, asset_class
- Outputs : DriftValidationResult (is_valid, severity, drift_pct, drift_points, max_acceptable_drift, message, risk_level, recommendation)
- Logique principale : 
  - Calcule le pourcentage d'écart de prix
  - Détermine la gravité en fonction du marché et de l'écart
  - Évalue le niveau de risque
  - Construit une recommandation et un message de validation
  - Dépendances internes : DriftSeverity, DriftValidationResult
- Parametres de tuning : non specifie