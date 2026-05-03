# Capitulation Anticipation

## Fonctionnalite

Le sentinel Capitulation Anticipation détecte les patterns de réversal de capitulation en combinant les signaux de panique (fear_bar) avec le contexte d'accumulation dans les zones de discount. Il génère des signaux LONG anticipatoires avant la confirmation traditionnelle par le playbook_engine. Ce sentinel opère en phase "CAPITULATION_REVERSAL" (semantic phase) pour le confluence engine.

Le bullish est déclenché lorsqu'un signal fear_bar panic_selling est détecté, avec une zone de discount, une accumulation, confirmation de volume, et absence de veto HTF bearish. Le bearish survient si le bias HTF est fortement bearish et non surmonté. Le neutral est retourné en cas de signal périmé, de rejet HTF, ou d'absence de conditions clés.

## Aspects techniques

- Type de sentinel : composite (structurel + contextuel)
- Inputs : candles, levels DB, htf_bias, autres sentinels (fear_bar_sentinel)
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, confluence_points)
- Logique principale : 
  1. Detection de fear_bar panic_selling + zone discount
  2. Verification d'accumulation et volume
  3. Veto HTF bearish (surmontable par absorption + volume)
  4. Scoring multiplicatif avec bonus pour absorption, sweep, close_position
- Dependances internes : fear_bar_sentinel, levels DB, market_filter
- Parametres de tuning : 
  - signal_lookback_minutes
  - min_fear_bar_conf
  - discount_zone_threshold
  - volume_threshold
  - base_score/max_score_cap
  - htf_override_vol_threshold
- Timeframes supportes : alignés avec range_lookback (50 candles), HTF 4h
