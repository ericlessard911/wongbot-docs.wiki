# Exhaustion

## Fonctionnalite

Le sentinel Exhaustion detecte les patterns de surcharge de momentum (RSI extreme avec pente inverse). Il identifie les situations de potentiel rebond ou consolidation apres mouvements prolonges. Le signal est emis en fonction de:

- RSI > 70 avec pente negative (bearish exhaustion)
- RSI < 30 avec pente positive (bullish exhaustion)

Les conditions declencheuses:
- RSI au niveau extremum (70/30)
- Pente RSI inverse par rapport au mouvement precedent
- Confirmation volumetrique (exhaustion avec volume reel)

Le sentinel retourne direction/bullish/bearish/neutral avec confiance (0-1) et metadonnees pour les playbooks ICT.

## Aspects techniques

- Type: structurel (contexte de momentum)
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), confiance (0-1), meta keys (rsi, pente, volume)
- Logique principale:
  1. Calcul RSI et pente sur N bougies
  2. Detection de pente inverse a l'extreme RSI
  3. Confirmation volumetrique
  4. Calcul de score normalise
- Dependances internes: indicators.indicators, market_filter, signature_enforcer
- Parametres de tuning:
  - rsi_period (14)
  - rsi_upper_threshold (70.0)
  - rsi_lower_threshold (30.0)
  - rsi_momentum_lookback (3)
  - volume_threshold (1.2)
  - volume_weight (0.2)
- Timeframes supportes: tous (filter explicite dans le code)
