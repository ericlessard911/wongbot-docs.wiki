# Core Engine

## Fonctionnalite
Le module OrchestratorCoreEngine encapsule la fonction orchestrator_core et gère les décisions de trading via des portes de signature. Il assure la conformité avec le système de base, inclut la vérification des signatures contextuelles (S-CTX-01), et gère les erreurs avec un mode de fallback. Ce module est invoqué lors de l'exécution des stratégies de trading pour valider les décisions et enregistrer des traces.

## Aspects techniques
- Type de module : orchestrator
- Inputs : engine, symbol, timeframe, sentinel_context
- Outputs : dict avec 'allowed', 'status', 'result', 'signature'
- Logique principale : 
  1. Vérification de l'activation du module
  2. Exécution de orchestrator_core avec gestion des erreurs
  3. Signature des décisions via SignatureEnforcer si activé
  4. Retour d'un dictionnaire structuré avec état et signature
- Dependances internes : BaseModule, ContextGateConfig, SignatureEnforcer, logger
- Parametres de tuning : _enabled, _adaptive, _weight, _trust, _lucidity, error_fallback_mode, signature_required