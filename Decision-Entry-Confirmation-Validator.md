# Entry Confirmation Validator

## Fonctionnalite
Le module valide si un trade doit être confirmer avant d'être exécuté. Il vérifie l'âge du signal et le temps restant avant la fermeture de la bougie pour décider si l'entrée est sécurisée ou si une attente est nécessaire. Ce module est invoqué lors de la validation des signaux d'entrée dans le pipeline de décision.

## Aspects techniques
- Type de module : gate
- Inputs : symbol, timeframe, entry_level, signal_time_utc, current_time_utc
- Outputs : (can_enter_now: bool, reason: str)
- Logique principale : 
  - Vérifie si le signal est trop ancien
  - Calcule le temps restant avant la fermeture de la bougie
  - Décide si l'entrée est possible ou si une confirmation est requise
- Dependances internes : datetime, logging
- Parametres de tuning : timeframe (dans get_entry_delay_recommendation), delay (dans get_entry_delay_recommendation)