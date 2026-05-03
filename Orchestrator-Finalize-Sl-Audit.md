# Finalize — Sl Audit

## Fonctionnalite
Le module gère l'audit des modifications de Stop Loss (SL) à travers différents modules (playbook_engine, ob_stop_gate, etc.). Il ajoute des enregistrements structurés dans core_packet["sl_audit"] et génère un résumé final pour les logs. Appelé par decision_builder avant de renvoyer FinalDecision.

## Aspects techniques
- Type : orchestrator
- Inputs : packet (dict), actor (str), action (str), sl_value, entry_price, rationale (str)
- Outputs : packet modifié avec trail['sl_audit'], et string de résumé
- Logique principale : 1. Ajoute un record structuré avec SL_value, rationale, timestamp 2. Formate trail en string "actor:action=sl_v(sl_pct)" pour log
- Dependances : playbook_engine, ob_stop_gate, cost_injector, decision_builder
- Parametres de tuning : non specifie