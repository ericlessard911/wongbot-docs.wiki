# Decision Validator

## Fonctionnalite

Le module Decision Validator orchestre toutes les validations des décisions avant leur exécution. Il vérifie des critères clés comme les ratios de risque (RR), les conditions de marché, l'alignement des signaux, l'absence de positions existantes et l'unicité des décisions. Il est invoqué par le processus principal d'orchestration pour assurer la conformité des décisions avant leur traitement par l'executor.

## Aspects techniques

- Type de module : orchestrator
- Inputs : core_packet (dictionnaire contenant les paramètres de la décision), engine (SQLAlchemy engine pour les requêtes DB)
- Outputs : ValidationResult avec ok=bool, reasons=list, checks=dict
- Logique principale : Exécute 10 validations distinctes (géométrie, RR brut, profit net, spread, alignement de biais, cooldown, duplication, session forex, SMC, position existante). Utilise une priorité des codes d'erreur pour déterminer la raison principale en cas de rejet multiple.
- Dependances internes : utils.logger, decision.reason_codes, orchestrator.models
- Parametres de tuning : DEFAULT_SPREADS (seuils de spread par type de marché), MAX_SPREADS (limites max de spread), REASON_PRIORITY (ordre de priorité des codes d'erreur)
