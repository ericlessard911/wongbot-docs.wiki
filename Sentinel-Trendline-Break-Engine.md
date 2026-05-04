# Trendline Break Engine

## Fonctionnalite
Le Trendline Break Engine détecte les ruptures de lignes de tendance sur plusieurs timeframes (5m, 15m, 1h, 4h). Il produit un consensus directionnel (bullish/bearish/neutral/indecisive) en combinant des signaux de différents TF. Le système utilise des métriques comme le score de tendance, le ratio de volume et la cohérence des pentes pour calculer la confiance. Ce sentinel est utilisé dans des playbooks comme counter_trend_ifvg et bos_continuation pour valider des structures.

Les conditions de déclenchement :
- bullish : rupture d'une tendance baissière (break_downtrend)
- bearish : rupture d'une tendance haussière (break_uptrend)
- neutral : consensus insuffisant, conflits ou absence de signaux valides

## Aspects techniques
- Type de sentinel : structurel
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral/indecisive), confiance (0-1), signed_score (-1-1), impacts[], logit_packet
- Logique principale : analyse chaque TF, calcule les poids selon le score, applique des caps de catégorie, combine les impacts logit
- Dependances internes : TrendlineBreakSentinel, levels DB tables, market_filter
- Parametres de tuning : k_tf_bonus_per_extra, k_quality_score_logit, k_volume_ratio_logit, k_retest_logit, k_conflict_logit, neutral_indecisive_threshold
- Timeframes supportes : 5m, 15m, 1h, 4h (filter explicite dans le code)