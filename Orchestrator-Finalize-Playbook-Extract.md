# Finalize — Playbook Extract

## Fonctionnalite
Module qui prepare les donnees de playbook pour les gates, en consolidant les signaux, les validations et les parametres strategiques. Invoque lors de la phase finalize pour structurer les resultats avant execution des trades.

## Aspects techniques
- Type: orchestrator
- Inputs: dict playbook_section (contenant plan_final, confidence, status, etc.)
- Outputs: dict avec status, valid, reason, confluence_score (normalise 0-1), entry/stop_loss/take_profit, conditions, order_blocks, direction, etc.
- Logique principale: Extraction et normalisation des donnees, gestion des scores de confiance, traitement des cas d'absence de clés
- Dependances internes: modules sentinels/, playbooks/, gates/
- Parametres de tuning: non specifie