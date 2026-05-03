# Dxy Correlation

## Fonctionnalite

Ce playbook détecte les corrélations institutionnelles entre le DXY synthétique et les paires forex. Il cible les scénarios de réversal où le DXY et une paire forex inverse (EUR/USD, GBP/USD) effectuent des sweeps opposés dans un window de 15 minutes. La philosophie d'entrée repose sur la confirmation de deux sweeps simultanés (DXY et paire) accompagnés d'un pattern de bougie (Hammer, Shooting Star, etc.) pour identifier le point d'entrée précis.

## Aspects techniques

- Symboles supportés : EUR/USD, GBP/USD (non spécifié pour d'autres paires)
- Timeframes supportées : 5m (patterns), 15m (liquidity targets)
- Inputs : sentinel_results (événements), bias, dxy_prices
- Conditions d'entrée : sweep DXY (bsl/ssl) + sweep paire inverse (bsl/ssl) dans 15 min, confirmation par pattern de bougie
- Calcul SL/TP : SL = 6 pips au-delà du pattern, TP = prochaine liquidity level non touchée sur 15m
- Paramètres : max_correlation_window_secs=900, sl_pips=6, min_confidence_confirmed=0.65, min_confidence_partial=0.40, rr_min_expected=1.5