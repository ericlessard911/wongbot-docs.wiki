# Trendline Break

## Fonctionnalité

Ce playbook détecte les ruptures de lignes de tendance à haut temps de trading (HTF) et enrichit le RSD (Risk Score Delta) avec des données de confluence. Il cible les scénarios où une ligne de tendance est brisée, soit en tant que rupture d'une tendance haussière (break_downtrend) soit en tant que rupture d'une tendance baissière (break_uptrend). La philosophie d'entrée repose sur la validation de la rupture via des indicateurs de volume, de moment et de régime de marché, tout en tenant compte de l'alignement avec les signaux HTF.

## Aspects techniques

- **Symboles supportés** : non spécifié
- **Timeframes supportées** : paramétrable via le paramètre `timeframe`
- **Inputs** : `trendline_signal` (contient `direction`, `confidence`, `context` avec des détails comme `trendline_pivots`, `break_type`, `volume_ratio`, `htf_bias`, `market_regime`)
- **Conditions d'entrée** : 
  - Validation de la ligne de tendance (STEP 1)
  - Confirmation de la rupture (STEP 2 avec `break_type` dans `confirmed_break_types`)
  - Vérification du volume et de la rétestation (STEP 4)
  - Alignement HTF (STEP 5 avec `htf_bonus_logit`/`htf_penalty_logit`)
  - Gestion du mood (STEP 6 avec `mood_window_size_bars` et `mood_cooldown_bars`)
- **Calcul SL/TP** : non spécifié
- **Paramètres** : 
  - `min_pivots` (min 2 pivots)
  - `confirmed_break_types` (types de ruptures valides)
  - `min_break_distance_pct` (0.12% minimum de distance de rupture)
  - `min_displacement_pct` (0.20% minimum de déplacement)
  - `min_body_ratio` (0.55 minimum de ratio de corps de bougie)
  - `max_age_bars_since_break` (40 bars max de délai)
  - `decay_window_bars` (30 bars de déclin linéaire)
  - `htf_bonus_logit` (0.18) / `htf_penalty_logit` (-0.14)
  - `regime_mul_*` (multiplicateurs selon le régime de marché)
  - `mood_window_size_bars` (200) / `mood_cooldown_bars` (20)
  - `max_positive_delta` (0.15) / `max_negative_delta` (-0.08)