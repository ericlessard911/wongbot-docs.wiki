# Finalize — Plan Lifecycle

## Fonctionnalite
Le module gère la vie des plans de trading (ENTRY_PENDING, WATCH, EXPIRE, EXECUTE) en analysant le prix actuel, les closes récents et les détails du plan. Il coordonne l'orchestration avec les décisions, gère les cooldowns de blacklist, et injecte les plans dans les packets. Il applique le Hope Model pour détecter les zones à risque et valide les retests de prix.

## Aspects techniques
- Type: orchestrator
- Inputs: current_price, recent_closes, plan details
- Outputs: actions (EXPIRE, EXECUTE, WATCH)
- Logique principale:
  - Évalue l'état du plan (ENTRY_PENDING, WATCH, EXPIRE)
  - Gère les cooldowns de blacklist
  - Injecte les plans dans les packets avec des métriques
  - Applique le Hope Model pour détecter les zones à risque
- Dependances internes: blacklist checks, plan persistence
- Parametres de tuning:
  - DEFAULT_POI_BUFFER_PCT (0.002)
  - DEFAULT_MAX_ENTRY_ATTEMPTS (2)
  - DEFAULT_SL_MODE ("wick")
  - HOPE_MIN_AGE_RATIO (0.35)
  - HOPE_BAD_TIME_PCT_TRIGGER (0.60)
  - HOPE_PROGRESS_MAX (0.15)