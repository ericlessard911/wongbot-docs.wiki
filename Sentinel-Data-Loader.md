# Data Loader

## Fonctionnalite

Le sentinel data_loader est un utilitaire centralisé pour charger les données OHLCV (Open/High/Low/Close/Volume) depuis la base de données PostgreSQL. Il sert de source de données pour tous les sentinels, fournissant des données historiques pour l'analyse. Ce sentinel ne génère pas directement un signal directionnel (bullish/bearish/neutral), mais fournit les données brutes nécessaires aux autres sentinels pour émettre des signaux.

Phase ICT : Ce sentinel opère dans la phase de Structure (analyse des données historiques) et Liquidity (disponibilité des données). Il ne traite pas directement les phases d'Accum/Trap/Expansion.

Conditions de déclenchement : Aucun déclencheur spécifique ne définit la direction. Les signaux directionnels sont émis par d'autres sentinels utilisant les données fournies par ce sentinel. Ce sentinel ne produit pas de direction en soi.

## Aspects techniques

- Type de sentinel : Structurel (fournit des données brutes pour d'autres sentinels)
- Inputs : Données OHLCV depuis la table `bot_trading.candles`, timeframe, symbol, et paramètres de pagination
- Outputs : DataFrame avec colonnes [Open, High, Low, Close, Volume, timestamp], format directionnel neutre (aucun signal émis directement)
- Logique principale : 
  1. Requête SQL paramétrée pour charger les données OHLCV
  2. Validation des données et conversion en DataFrame
  3. Tri chronologique et nettoyage des données
- Dependances internes : 
  - `utils.db_engine` pour la connexion à la base de données
  - `pandas` pour le traitement des données
  - `sqlalchemy` pour la requête SQL
- Parametres de tuning : 
  - `limit` dans `load_candles_from_db` (100 par défaut)
  - `required_count` dans `ensure_candles` (50 par défaut)
- Timeframes supportés : 5m, 1h, 4h, 1d, 1w (explicitement définis dans le code)
