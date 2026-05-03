# Confidence Trace Integrator

## Fonctionnalite
Module orchestrator qui cree des instances de ConfidenceTracer a partir d'un core_packet normalise. Integre dans la pipeline de finalisation, il normalise la confiance (clamping entre 0.01 et 0.99), ajoute un trace_id pour correlation, et retourne l'objet tracer.

## Aspects techniques
- Type : orchestrator
- Inputs : core_packet (symbol, timeframe, confidence)
- Outputs : instance ConfidenceTracer avec trace_id
- Logique principale :
  - Extraction des champs clés du core_packet
  - Normalisation de la confiance (clamping)
  - Creation du tracer avec trace_id unique
  - Log debug avec correlation ID
- Dependances : ConfidenceTracer, utils.logger
- Parametres de tuning : non specifie