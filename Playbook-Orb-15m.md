# Orb 15m

## Fonctionnalité

Le playbook détecte les breakouts au-delà du range d'ouverture (ORB) de la première bougie 15m de chaque session institutionnelle (London, New York, Tokyo). Il cible des scénarios de tendance forte en capturant des entrées confirmées par une direction cohérente avec le bias du timeframe supérieur (HTF). La philosophie d'entrée repose sur la validation du breakout par un écart significatif par rapport au range ORB et une corrélation avec le mouvement du HTF.

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes supportés : 15m
- Inputs : sentinel_results (résultats des signaux), bias (HTF), payload (contexte)
- Conditions d'entrée : prix en dehors du range ORB + confirmation par alignement HTF + écart minimum de 0.1% du range
- Calcul SL/TP : SL = prix d'entrée - (range * 0.001), TP = prix d'entrée + (range * 2.5) (multiplieur configurable)
- Paramètres : min_rr (2.0), tp_mult (2.5), max_chase_pct (0.3%), min_range_pct (0.1%), session_boost_ny (0.05), session_boost_london (0.03), htf_bias_impact (0.10), require_htf_alignment (bool), htf_dual_filter (bool), price_decimals (3)