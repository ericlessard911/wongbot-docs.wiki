# Guardian Singleton

## Fonctionnalité
Module singleton centralisé pour gérer une seule instance de GuardianController à travers tous les modules. Assure la réutilisation d'une instance unique par processus, utilisé par orchestrator_finalize.py, trade_shadow.py et tout autre module nécessitant un accès centralisé au GuardianController.

## Aspects techniques
- Type de module : singleton
- Inputs : aucun (gestion d'état interne)
- Outputs : instance GuardianController
- Logique principale :
  - Création de l'instance à la première appel de get_guardian()
  - Réinitialisation via reset_guardian() pour tests
- Dependances internes : decision.guardian_controller.GuardianController
- Paramètres de tuning : non spécifié