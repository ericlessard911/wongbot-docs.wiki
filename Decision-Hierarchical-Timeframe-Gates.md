# Hierarchical Timeframe Gates

## Fonctionnalite
Le module hierarchical_timeframe_gates.py implemente un systeme de validation en cascade pour les signaux de trading sur differents horizons temporels (4H → 1H → 5M). Il valide les signaux en cascade (fail-fast), transmet le contexte entre les etapes, rejette les signaux faibles precoce et trace les operations. Ce module est invoque par le pipeline de decision pour filtrer les signaux avant execution.

## Aspects techniques
- Type de module : Gate
- Inputs : sentiment_4h/sentiment_1h/sentiment_5m (dictionnaires), entry_price_5m (float)
- Outputs : TimeframeGateResult (objet avec passed, score, confidence, contexte technique)
- Logique principale :
  1. Validation 4H : score ≥60, conf ≥0.7, direction non neutre
  2. Validation 1H : alignement avec 4H, phase non opposee, zone d'entrée identifiée
  3. Validation 5M : entrée dans zone 1H, direction confirmée, RR ≥1.5
  4. Cascade fail-fast (rejet dès la première echec)
- Dependances internes : logger, db_engine, trace_id_manager
- Parametres de tuning : thresholds (min_score, min_conf) pour chaque timeframe