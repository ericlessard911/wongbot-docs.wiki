# Mood Integration Helper

## Fonctionnalite
Le module intègre le système d'humeur dans le flux de décision du DecisionEngine. Il : 1. Interroge l'humeur au niveau des sentinelles (pénalité de confiance), 2. Calcule l'humeur globale (état du marché + multiplicateur de risque), 3. Écrit l'historique d'humeur en base de données (déduplication horaire), 4. Transmet la pénalité à la calcul de final_confidence. Appelé via integrate_mood() dans le processus de décision.

## Aspects techniques
- Type : helper
- Inputs : symbol, sentinel_name, timeframe, raw_confidence, guardian_state, has_new_signal, new_bar_closed
- Outputs : dict avec final_confidence, mood_penalty, global_health, market_state, risk_multiplier
- Logique principale : 1. Calcul pénalité sentinel, 2. Écriture historique, 3. Calcul humeur globale, 4. Construction contexte de décision
- Dependances : sentinels.mood_manager, utils.logger
- Paramètres de tuning : non spécifié