# Compression High Risk Context

## Fonctionnalité

Ce sentinel détecte l'état du marché : compression de plage + volatilité élevée. Il est utilisé pour bloquer certains playbooks (breakout, displacement) et permettre uniquement les playbooks sécurisés (range, sweep) dans des marchés chaotiques.

Le signal est actif lorsque : 
- La compression de plage est détectée (ATR bas par rapport à la moyenne 20-period)
- ET la volatilité est élevée (écart type des fermetures > seuil)

La confiance reflète la force de la combinaison compression/volatilité. Elle est utilisée par PlaybookGate pour décider si le veto est absolu.

## Aspects techniques

- Type de sentinel : contextuel
- Inputs : DataFrame, symbol, timeframe, compression_window, compression_threshold, volatility_window, volatility_threshold
- Outputs : direction='neutral' (car contextuel), confiance (0-1), meta keys (compression_detected, volatility_high, etc.)
- Logique principale : 
  1. Calcul de l'ATR et de la compression
  2. Calcul de la volatilité via l'écart type des retours
  3. Détection de chaos (compression + volatilité élevée)
  4. Calcul de la confiance comme combinaison des forces de compression/volatilité
- Dépendances internes : DataFrame, utils.logger, paramètres de seuil
- Paramètres de tuning : compression_window, compression_threshold, volatility_window, volatility_threshold
- Timeframes supportés : tous (via paramètre timeframe)
