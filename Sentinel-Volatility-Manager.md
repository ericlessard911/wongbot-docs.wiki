# Volatility Manager

## Fonctionnalite

Le Volatility Manager détecte les niveaux de volatilité (bas, normal, élevé) via le ratio de volatilité calculé à partir de l'ATR (Average True Range) et des données OHLCV. Il opère en phase de Structure (analyse des tendances) et Liquidity (mesure des mouvements de prix). Les conditions de déclenchement sont basées sur le ratio de volatilité par rapport aux seuils configurables (low_th et high_th) : bullish si ratio > high_th, bearish si ratio < low_th, neutral sinon. Ce sentinel fournit des métriques pour les playbooks ICT (comme counter_trend_ifvg) sans émettre directement une direction.

## Aspects techniques

- Type de sentinel : structurel / directionnel
- Inputs : données OHLCV, niveaux DB, htf_bias, autres sentinels
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (thresholds, regime_trend)
- Logique principale : calcul de l'ATR -> ratio de volatilité -> détermination du regime (LOW/NORMAL/HIGH) via seuils -> score de volatilité (0-1) via mapping tanh
- Dependances internes : levels DB tables, market_filter, autres sentinels
- Parametres de tuning : atr_period=14, lookback_bars=50, low_th=0.70, high_th=1.30, stale_after_sec=600
- Timeframes supportes : 5m (par défaut), configurable via le constructeur
