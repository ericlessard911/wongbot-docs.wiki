# Finalize — Post Actions

## Fonctionnalite
Le module gère les actions post-décision après la finalisation d'une opération de trading. Il exécute des audits post-gate, des annonces (VIP/Telegram/Discord) et la publication des décisions par niveau de priorité (T1/T2/T3). Ces actions sont non bloquantes et ne doivent jamais provoquer la panne du processus de finalisation.

## Aspects techniques
- Type de module : orchestrator
- Inputs : engine, core_packet (dictionnaire), final_decision, validation, gate_result
- Outputs : Aucun (actions effectuées in-place)
- Logique principale :
  - Audit post-gate (exécution d'un hook si disponible)
  - Annonce de la décision si take_trade=True
  - Publication des décisions par niveau si disponible
- Dependances internes : decision.post_gate_hook, decision.announce, execution.pending_decisions_processor
- Parametres de tuning : Aucun paramètre spécifique dans _DEFAULT_PARAMS ou variables MAJUSCULES