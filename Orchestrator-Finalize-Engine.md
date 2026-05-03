# Finalize Engine

## Fonctionnalite
Le module OrchestratorFinalizeEngine est le point de décision final du système. Il enveloppe la fonction orchestrator_finalize pour ajouter une vérification de signature (S-CTX-01) et garantir la traçabilité des décisions. Il est invoqué après le traitement des signaux et des confluences pour valider les décisions de trading avant exécution.

## Aspects techniques
- Type de module : orchestrator
- Inputs : engine (SQLAlchemy), core_packet (dictionnaire contenant symbol, timeframe, etc.), risk_config (optionnel)
- Outputs : dictionnaire avec allowed (bool), status, result, signature, decision_code, reason_code, gate_status
- Logique principale :
  1. Vérification de l'activation du module
  2. Import dynamique de orchestrator_finalize
  3. Exécution de la finalisation avec gestion d'erreur
  4. Analyse du résultat pour déterminer allowed (accepted/rejected)
  5. Signature de la décision avec enforcer si activé
  6. Journalisation du statut final
- Dependances internes : BaseModule, ContextGateConfig, SignatureEnforcer, utils.logger
- Parametres de tuning :
  - _enabled (bool)
  - _adaptive (bool)
  - _weight (float)
  - _trust (float)
  - _lucidity (float)
  - error_fallback_mode (str: 'reject')
  - signature_required (bool)