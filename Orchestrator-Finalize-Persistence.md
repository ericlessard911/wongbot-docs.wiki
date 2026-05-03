# Finalize — Persistence

## Fonctionnalite
Le module persistence.py gère la persistance des décisions de trading et des snapshots de coûts au stade DECISION. Il assure la sauvegarde des données critiques dans la base de données, avec un comportement de "soft fail" pour les erreurs de persistance (ne bloque pas l'orchestration). Ce module est invoqué après la prise de décision finale pour archiver les informations techniques et analytiques.

## Aspects techniques
- Type de module : writer
- Inputs : engine, core_packet (dictionnaire contenant les données de signal), final_decision (objet décision)
- Outputs : dict {"ok": bool, "decision_id": int, "snapshot_ok": bool, "stopped": bool}
- Logique principale :
  1. Persister la décision avec DecisionWriter
  2. Mettre à jour les sentinels_tracking avec le decision_id
  3. Persister le snapshot de coûts avec des données de friction, slippage, frais de marché
- Dependances internes : DecisionWriter, sqlalchemy, utils.logger
- Parametres de tuning : AUCUN paramètre dans _DEFAULT_PARAMS ou variables MAJUSCULES