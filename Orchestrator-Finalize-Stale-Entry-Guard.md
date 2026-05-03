# Finalize — Stale Entry Guard

## Fonctionnalite
Le module `stale_entry_guard.py` agit en tant que gate (#1c) pour bloquer les boucles de décisions zombie. Il vérifie si un symbole+entry_price a déjà eu suffisamment de rejets (MAX_STALE_HITS) dans la fenêtre de lookback (LOOKBACK_HOURS). Deux mécanismes principaux : 1) un check de déviation prix en temps réel (comme l'executor mais plus tôt), 2) un comptage des rejets répétés pour un même niveau d'entrée. Ce module est invoqué avant la génération de décisions pour éviter les entrées stales.

## Aspects techniques
- Type : gate
- Inputs : core_packet (symbol, timeframe, entry_price, direction, confidence)
- Outputs : None (OK) ou dict de rejet (reason_code, deviation_pct, etc.)
- Logique principale :
  1. Check de déviation prix actuel vs entry_price (avec tolerance directionnelle)
  2. Comptage des rejets stales (reason_code dans STALE_COUNTABLE_REASONS) dans lookback_minutes
- Dependances internes : utils.logger, manager.module_tuning, sqlalchemy
- Parametres de tuning :
  - MAX_STALE_HITS (2)
  - LOOKBACK_HOURS (6)
  - MAX_ENTRY_DEVIATION_PCT (0.03)
  - TF_LOOKBACK_MINUTES (dict)
  - STALE_COUNTABLE_REASONS (tuple)
  - _GUARD_CFG_TTL (300s)
  - _GUARD_CFG_CACHE (dict)
