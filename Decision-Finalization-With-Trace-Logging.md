# Finalization With Trace Logging

## Fonctionnalite
Ce module gère la finalisation des décisions et le logging des traces de confiance dans un environnement de trading. Il sert de point d'entrée principal pour enregistrer les résultats finalisés et leurs traces de confiance, sans bloquer le pipeline. Appelé par le DecisionEngine pour traiter les résultats et générer des logs pour le console et les dashboards.

## Aspects techniques
- Type de module: Helper
- Inputs: finalized_result (dict contenant les résultats finalisés), symbol, timeframe
- Outputs: None (logs seulement)
- Logique principale:
  - Extraction de la trace de confiance via _extract_confidence_tracer ou _extract_confidence_trace_json
  - Formatage compact de la trace pour logging
  - Enregistrement des logs via le logger
  - Gestion des erreurs avec logging sans blocage du pipeline
- Dependances internes: utils.logger, helpers (_safe_get, extraction de traces)
- Parametres de tuning: Aucun paramètre spécifié dans _DEFAULT_PARAMS ou params.get()