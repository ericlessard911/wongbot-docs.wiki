# Guardian Broker Rules

## Fonctionnalite
Le module GuardianBrokerRules est une couche de validation et de conformité pour les règles spécifiques aux brokers. Il valide les trades avant leur exécution, surveille la conformité à intervalles réguliers, et vérifie les conditions d'exit. Il s'intègre aux contrôles de Guardian pour respecter les limites de levier, les tailles de position, les pertes quotidiennes, et les règles anti-scalping.

## Aspects techniques
- Type de module: Gate
- Inputs: Identifiants de compte, paramètres de trade (prix, quantité, levier, risque)
- Outputs: Statut de validation (allowed), listes de violations, raison du rejet
- Logique principale:
  - Chargement des règles du broker via BrokerRulesManager
  - Calcul des pertes quotidiennes/accumulées
  - Vérification des limites de levier, taille de position, et durées minimales
  - Gestion des modes demo/live avec des seuils de vigilance
- Dependances internes: BrokerRulesManager, engine SQLAlchemy
- Parametres de tuning:
  - `max_daily_drawdown_pct`
  - `max_total_drawdown_pct`
  - `min_hold_time_sec`
  - `max_daily_loss_usd`