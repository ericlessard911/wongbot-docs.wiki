# Finalize — Ob Stop Gate

## Fonctionnalite
Le module `ob_stop_gate` est un gate de validation du stop-loss (SL) dans la pipeline d'orchestration. Il vérifie que le SL proposé respecte le budget temporel basé sur l'ATR (Average True Range) et injecte des impacts de confiance dans le moteur de confiance. Ce gate est invoqué après la vérification préliminaire (GATE#1) et avant le gate de ratio de risque (RR gate), car le RR doit être calculé sur un SL valide.

## Aspects techniques
- **Type de module** : Gate
- **Inputs** : core_packet (contenant entry_price, stop_loss, direction, ATR, etc.), build_response_fn, persist_rejected_fn, engine
- **Outputs** : None (si le gate est passé) ou un dictionnaire de rejet dur (si SL hors régime)
- **Logique principale** : 
  1. Extraire entry, SL, direction, ATR, pip_size, et bornes OB depuis le packet
  2. Valider les données minimales (entry et SL)
  3. Calculer la politique OB-stop via `compute_ob_stop_policy`
  4. Rejeter dur si SL hors régime (OBSL-REJECT-SL_OUT_OF_REGIME)
  5. Injecter des impacts de confiance via `ConfidenceEngine` si OK
- **Dépendances internes** : `ConfidenceEngine`, `compute_ob_stop_policy`, `utils.logger`
- **Paramètres de tuning** : 
  - `_JJP_PAIRS` (paires JPY)
  - `_CRYPTO_QUOTE_SUFFIXES` (suffixes crypto)
  - `_DEFAULT_PARAMS` (non spécifié dans le code)
  - `vol_factor` (facteur de volatilité)
  - `mode_hint` (mode de gestion du SL)
  - `structure_invalidation` (niveau de validation de structure)
  - `instrument_type` (type d'instrument)
  - `allow_tight_retry` (permis de retry serré)
  - `regime_volatility_factor` (facteur de volatilité du régime)
