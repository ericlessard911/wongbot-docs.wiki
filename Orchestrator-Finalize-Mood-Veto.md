# Finalize — Mood Veto

## Fonctionnalite
Le module "mood_veto" est un gate de finalisation qui applique une politique de veto basée sur l'état d'esprit (mood) du système. Il bloque les nouvelles trades lorsque le multiplicateur de risque d'entrée (entry_risk_multiplier) est nul, en renvoyant une réponse structurée pour interrompre le processus. Ce module est invoqué en fin de pipeline, après l'évaluation des risques et des signaux, pour respecter la règle "surf the wave" en cas de conditions critiques.

## Aspects techniques
- Type de module : gate
- Inputs : symbol (str), timeframe (str), core_packet (Dict), entry_risk_multiplier (float)
- Outputs : dict (réponse structurée) ou None
- Logique principale :
  1. Vérifie si entry_risk_multiplier == 0.0
  2. Si oui, loggue un avertissement et retourne une réponse de blocage via build_policy_block_response()
  3. Sinon, retourne None
- Dependances internes : utils.logger, orchestrator.finalize.response_builder
- Parametres de tuning : entry_risk_multiplier (vérifié contre 0.0)