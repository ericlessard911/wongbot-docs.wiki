# Finalize — Decision Builder

## Fonctionnalite
Le module `decision_builder` construit la décision finale à partir des données du core_packet, des résultats de la porte de validation et des paramètres de risque. Il normalise la direction du trade, vérifie les conflits entre le sens de la tendance (bias) et la direction du trade, applique un minimum de distance pour le stop-loss (SL floor), et injecte des plans de protection par défaut si nécessaire. Ce module est invoqué à la fin du processus de prise de décision avant la persistance dans la base de données.

## Aspects techniques
- **Type de module** : Orchestrator
- **Inputs** : core_packet (dictionnaire contenant les données du trade), validation, gate_result, verbosity, entry_risk_multiplier
- **Outputs** : objet FinalDecision avec les paramètres du trade, le statut de la porte, les raisons de rejet, et des méta-données
- **Logique principale** : 
  1. Vérification des types des entrées
  2. Normalisation de la direction du trade
  3. Audit des conflits entre bias et direction
  4. Application du SL floor selon le TF
  5. Injection de plans de protection par défaut si le playbook est muet
  6. Construction du FinalDecision avec les paramètres calculés
- **Dépendances internes** : utils.logger, orchestrator.models, orchestrator.decision_gate, plan_generator.short_rr_optimizer, orchestrator.packet_utils
- **Paramètres de tuning** : 
  - `_BE_BUFFER_PCT` (0.0015) : pourcentage de buffer pour le breakeven
  - `_SL_FLOOR_FALLBACK` : seuils minimaux de SL selon le TF
  - `_SL_FLOOR_TTL_SEC` (300) : durée de vie du cache des seuils SL