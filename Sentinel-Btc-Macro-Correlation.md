# Btc Macro Correlation

## Fonctionnalite

Ce sentinel publie l'état global de la tendance BTC comme signal contextuel standardisé, permettant aux playbooks et gates de le consulter via l'interface canonique des sentinels. Il ne détecte pas de structure directement mais sert de pont vers le module `btc_macro_state` (cache, exécuté une fois par cycle). Il opère en phase STRUCTURE, fournissant un contexte neutre par défaut. Les conditions bullish/bearish dépendent des évaluations de conflits dans `btc_macro_state` (ex: `long_eval.conflict_long`), mais le signal reste neutre car ce sentinel ne vote pas sur la direction.

## Aspects techniques

- Type de sentinel : contextuel
- Inputs : état macro BTC (cache), vérification d'éligibilité BTC
- Outputs : direction='neutral', confiance=0.0, meta keys (btc_trend, regime, eligibility)
- Logique principale : 
  1. Lit l'état macro BTC via `get_btc_macro_state`
  2. Évalue conflits long/short via `evaluate_direction_conflict`
  3. Retourne un signal neutre avec métriques contextuelles (btc_strength, snapshot_age_seconds)
- Dependances internes : `macro.btc_macro_state`, `utils.asset_class.is_btc_macro_eligible`
- Parametres de tuning : AUCUN paramètre dans _DEFAULT_PARAMS ou params.get() (le module est statique)
- Timeframes supportes : AUCUN filter explicite (le module est indépendant des TF)
