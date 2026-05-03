# Loss Streak Circuit Breaker

## Fonctionnalité

Module de gestion de circuit de coupure basé sur les pertes consécutives. Il bloque les symboles ou les comptes après un certain nombre de pertes stop-loss (SL) consecutives. Deux niveaux de protection : 

1. Niveau SYMBOL : N pertes SL consécutives sur le même symbole → blocage du symbole
2. Niveau COMPTE : N pertes totales dans une fenêtre glissante → blocage de tout le trading

Intégré dans orchestrator/decision_gate.py::pre_gate().

## Aspects techniques

- Type de module : gate
- Inputs : symbole, nom du broker, paramètres de config
- Outputs : dictionnaire avec 'blocked', 'reason_code', 'reason', 'streak_count' (pour SYMBOL) ou 'loss_count', 'total_pnl' (pour COMPTE)
- Logique principale : 
  - Requête SQL pour récupérer les trades récents
  - Vérification des SL consecutives
  - Calcul du cooldown restant
  - Journalisation des alertes
- Dépendances internes : sqlalchemy, gate_config_loader
- Paramètres de tuning : 
  - symbol_max_consecutive_sl
  - symbol_cooldown_hours
  - account_max_losses
  - account_cooldown_hours
  - account_lookback_hours
