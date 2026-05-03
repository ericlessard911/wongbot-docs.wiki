# Finalize — Response Builder

## Fonctionnalite
Le module `response_builder` construit des réponses compatibles avec les systèmes legacy après la finalisation des décisions. Il gère les sorties prématurées (policy_denied/on_hold/no_signal) et assure un fail-safe fatal en cas d'erreur, sans faire crasher la boucle en temps réel. Ce module est invoqué à la fin du pipeline d'orchestration pour structurer les données de décision et les envoyer aux composants externes.

## Aspects techniques
- Type de module : orchestrator
- Inputs : core_packet (dictionnaire de données brutes), final_decision (objet FinalDecision), validation (résultats de validation), gate_result (résultats des gates)
- Outputs : dictionnaire avec status (ok/rejected), summary (résumé des données), decision (compatibilité legacy), full (sous-ensemble sécurisé de core_packet)
- Logique principale :
  - Extraction de données via _get() pour éviter les erreurs KeyError/AttributeError
  - Construction du summary avec des valeurs par défaut et des conversions (ex: bool(), float())
  - Filtrage du safe_core_packet pour éviter les références circulaires
  - Gestion des erreurs avec logging et retour de réponse d'erreur
- Dependances internes : utils.logger, orchestrator.models, orchestrator.decision_gate
- Parametres de tuning : Aucun paramètre explicite dans _DEFAULT_PARAMS ou params.get() (non specifie)