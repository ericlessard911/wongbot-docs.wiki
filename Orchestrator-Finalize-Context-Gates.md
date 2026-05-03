# Finalize — Context Gates

## Fonctionnalite
Le module `context_gates.py` orchestre les *gates* (filtres contextuels) qui décident si un trade est autorisé avant exécution. Il intègre des règles de confluence, de volatilité, de régime macro (BTC), de risque de sur-exposition, et des contrôles de cohérence avec les signaux sentinels. Appelé en fin de pipeline, il bloque les trades en contradiction avec les stratégies ou les seuils de risque.

## Aspects techniques
- **Type** : Orchestrator
- **Inputs** : `core_packet` (dictionnaire contenant symbol, timeframe, playbook, sentinels, etc.)
- **Outputs** : `early_reject_response` (dictionnaire de rejet prématuré) ou `None`
- **Logique principale** :
  1. Exécute séquentiellement des *gates* (PlaybookGate, HTF conflict, BTC macro, etc.)
  2. Chaque gate retourne un rejet si condition violée (ex: 2 HTF opposés, BTC trend opposé)
  3. Gère les erreurs en mode *fail-closed* en FUNDED (raise) ou *fail-soft* (log + None)
- **Dépendances internes** : `PlaybookGate`, `response_builder`, `sentinels_tracking`, `htf_oppose_threshold_by_tf`
- **Paramètres de tuning** : `_HTF_OPPOSE_FALLBACK` (seuil HTF opposés par TF), `BTC_MACRO_PHASE` (phase d'analyse macro BTC), `WONG_HTF_OPPOSE_TF_DISABLE` (désactive seuil HTF)
