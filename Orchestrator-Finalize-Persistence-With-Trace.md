# Finalize — Persistence With Trace

## Fonctionnalite

Ce module encapsule la fonction `persist_decision_and_snapshot` pour ajouter des traces de confiance (confidence trace) dans le packet persisté. Il permet de stocker des audits et des trails de prise de décision sans modifier le packet d'origine. Appelé par les modules de finalisation pour enrichir les décisions avec des métadonnées de confiance.

## Aspects techniques

- Type de module : Orchestrator
- Inputs : core_packet (dict), final_decision, confidence_tracer (optionnel)
- Outputs : dict avec audit.trace_version, audit.confidence_trace et audit.confidence_audit_report injectés
- Logique principale :
  - Copie profonde du core_packet
  - Injection des traces de confiance si disponible
  - Appel de `persist_decision_and_snapshot`
  - Ajout du tracer dans le résultat final
- Dependances internes : `deepcopy`, `persist_decision_and_snapshot`
- Parametres de tuning : `confidence_tracer` (optionnel dans les signatures de fonctions)