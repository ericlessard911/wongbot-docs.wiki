# Finalize — Guardian Proposal

## Fonctionnalite
Le module "Guardian Proposal" est un gate d'orchestration qui applique des pénalités de confiance douces (multipliers) basées sur des signaux faibles, sans jamais rejeter une proposition. Il produit une traçabilité auditable des ajustements appliqués et injecte efficacement la confiance ajustée dans le core_packet. Ce module est invoqué en phase de proposition (proposal stage) pour modifier la confiance brute avant validation finale.

## Aspects techniques
- Type de module : orchestrator
- Inputs : core_packet (dictionnaire contenant les données de trading), playbook_gate_result (résultat du gate précédent)
- Outputs : dictionnaire avec "confidence_adjusted", "multiplier_total", "adjustments" (liste des règles appliquées), "decision_hint"
- Logique principale :
  1. Extraction de la confiance brute depuis le core_packet
  2. Évaluation des règles (G-14, G-07, G-22, G-MULTITF, G-CONSENSUS)
  3. Calcul du multiplicateur total et ajustement de confiance
  4. Injection de la confiance ajustée dans le core_packet via inject_proposal_result
- Dependances internes : utils.logger, helpers (_clamp01, _safe_float, _safe_str), load_multitf_context, apply_multitf_confidence_adjustment
- Parametres de tuning :
  - RULES (dictionnaire de règles avec multiplicateurs et codes de raison)
  - _DEFAULT_PARAMS (non spécifié dans le code)
  - rr_soft_min, rr_hard_min (paramètres dans core_packet pour RR borderline)
  - trendline_slope_min_deg (paramètre dans core_packet pour pente faible)
