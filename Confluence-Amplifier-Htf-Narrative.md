# Amplifier — Htf Narrative

## Fonctionnalite

L'amplificateur HTF Narrative enrichit le contexte confluence en calculant un delta basé sur l'alignement entre la direction du trade et les biais HTF (H4/D1), les seuils de confiance, et les métriques de liquidité/narratif. Il est invoqué par confluence_engine (pour renforcer les signaux) et playbook_engine (pour ajuster les décisions). En standalone, il analyse les paquets HTF pour générer des deltas exploitables par l'executor.

## Aspects techniques

- Type de module : amplifier
- Inputs : core_packet (trade_direction, htf_context, metrics)
- Outputs : delta (float), reason_code, confidence_source, htf_bias_state, details (bonus_reasons, counter_trend)
- Logique principale : Vérifie l'alignement H4/D1 avec la direction du trade, applique des bonus/pénalités selon la structure, liquidité et narrative, clamped entre -0.20 et +0.30.
- Dependances internes : helpers de normalisation, gestion des erreurs, extraction de contexte
- Parametres de tuning : MIN_CONFIDENCE_APPLY=0.58, MIN_H4_BIAS_CONFIDENCE=0.55, MIN_D1_BIAS_CONFIDENCE=0.52, HTF_STRUCTURE_BONUS=0.05, LIQUIDITY_CONTEXT_BONUS=0.04, STRONG_NARRATIVE_BONUS=0.03, COUNTER_TREND_PENALTY=-0.16