# Finalize — Precheck

## Fonctionnalite
Le module `orchestrator/finalize/precheck.py` agit en tant que gatekeeper final avant l'exécution d'une décision de trade. Il vérifie les prérequis critiques : respect des règles de timeframe (1w/1d bloqués), existence et validité du playbook, présence des prix d'entrée/SL/TP, et enregistrement des rejets dans la DB pour traçabilité. C'est le dernier point de contrôle avant la finalisation.

## Aspects techniques
- Type de module : **Gate** (final)
- Inputs : `core_packet` (dictionnaire de données), `symbol`, `timeframe`
- Outputs : `None` (validation) ou réponse de rejet (dictionnaire)
- Logique principale :
  1. Vérifie les règles de timeframe (1w/1d bloqués)
  2. Valide l'existence et l'état du playbook (statut validé)
  3. Exige la présence et la validité des prix d'entrée/SL/TP
  4. Enregistre les rejets dans `bot_trading.decisions` avec raison et contexte
- Dependances internes : `volatility_manager`, `sqlalchemy`, `utils.logger`
- Paramètres de tuning : `_DEFAULT_PARAMS` (non spécifié), `symbol`, `timeframe`, `playbook_id`, `direction`, `confidence`, `entry_price`, `stop_loss`, `take_profit`, `rr_ratio`