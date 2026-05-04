# Guardian History Tracker

## Fonctionnalite

Ce sentinel suit les evaluations du Guardian dans le temps et calcule des metriques temporelles (score_delta, blocked_streak, time_in_caution). Il est utilise dans la phase de Structure pour surveiller la coherence des evaluations. Les conditions de declenchement sont basees sur l'etat du Guardian (APPROVED/CAUTION/BLOCKED) et ses scores, sans direction explicite.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : evaluations du Guardian (guardian_status, guardian_score, metrics, thresholds_applied)
- Outputs : {'guardian_score_delta', 'blocked_streak', 'time_in_caution_seconds', 'persisted', 'history_id'}
- Logique principale : calcule les deltas, les streaks, persiste dans guardian_history avec alertes pour streaks longs ou durees de CAUTION elevées
- Dependances internes : sqlalchemy, utils.logger, config.config, utils.db_engine
- Parametres de tuning : non specifie
- Timeframes supportes : non specifie