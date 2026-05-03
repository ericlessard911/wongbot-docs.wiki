# Protection Plans

## Fonctionnalite
Le module gère les stratégies de protection des trades (break-even, partial TP, trailing stops) via des dataclasses. Il est invoqué par les playbooks pour définir les règles de protection, et par l'executor pour appliquer mécaniquement les plans sans prise de décision.

## Aspects techniques
- Type : orchestrator
- Inputs : paramètres de protection (activation_r, close_pct, trigger_r, etc.)
- Outputs : structures ProtectionPlan (contenant BreakevenPlan, PartialTPPlan, TrailingPlan)
- Logique principale : validation des contrats (ex: legs triés, total_pct <= 0.95), sérialisation en dict, fallback par TF
- Dependances internes : dataclasses, typing
- Parametres de tuning : activation_r (dans make_default_for_tf), min_tp_progress (BreakevenPlan), noise_buffer_r (BreakevenPlan)