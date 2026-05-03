# Finalize — Cost Drag

## Fonctionnalite
Le module `cost_drag.py` calcule et valide l'impact des frais de trading (cost drag) sur les positions ouvertes. Il est invoqué après le calcul des seuils de confiance (confidence) et avant les vérifications de risque (RR). Il ajuste la confiance brute en fonction des coûts et produit un signal de validation pour le gate final.

## Aspects techniques
- Type de module : Orchestrator
- Inputs : core_packet (symbol, timeframe, entry/tp/sl prices, confidence sources)
- Outputs : cost_drag_result (avec confidence_after_cost), reason_code, soft_reject
- Logique principale :
  1. Extraire les prix et confiance depuis core_packet
  2. Calculer cost_drag via `calculate_cost_drag`
  3. Valider les seuils de risque (RR) et confiance ajustée
  4. Enregistrer source de confiance brute pour observabilité
- Dependances internes : `decision.cost_drag_calculator`
- Parametres de tuning :
  - `pip_value` (valeur par défaut 0.0001 pour forex)
  - `raw_confidence` (priorité : plan_final > playbook_meta > confluence)
