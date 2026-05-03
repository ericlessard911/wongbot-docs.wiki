# Playbook Prefilter

## Fonctionnalite

Le module `playbook_prefilter.py` agit en tant que *gate* de pré-filtrage avant la sélection des playbooks. Il vérifie 5 critères de base (timeframe, guardian, prix valides, RR >1.0, close_15m) pour rejeter immédiatement les signaux non conformes. Ce gate est invoqué avant le scoring des playbooks par le `playbook_selector`.

## Aspects techniques

- Type de module : orchestrator
- Inputs : core_packet (dict), symbol (str), timeframe (str)
- Outputs : None (si passé) ou dict (rejection reason)
- Logique principale :
  - Vérifie les 5 gates séquentiellement
  - Retourne un dict de rejet si un gate échoue
  - Loggue les erreurs sans stopper le processus
- Dependances internes : policy.timeframe_policy, decision.guardian_controller
- Parametres de tuning : non specifie