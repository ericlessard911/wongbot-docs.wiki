# Risk Conflict Loader

## Fonctionnalite

Le module charge les règles de gestion des conflits de risque (RiskConflictConfig) et les poids de traitement (TFWeights) depuis la base de données `bot_trading.conflict_rules_v1`. Il permet des surcharges par marché (CRYPTO/FOREX/INDICES/COMMODITIES) et par symbole. En cas d'échec de chargement depuis la DB, il utilise des valeurs par défaut sécurisées. Ce module est invoqué par `confluence_engine` (pour filtrer les signaux) et `playbook_engine` (pour ajuster les décisions), et peut être utilisé en standalone pour des analyses de règles.

## Aspects techniques

- Type de module : loader
- Inputs : `market_type` (str), `symbol` (str)
- Outputs : tuple `(RiskConflictConfig, TFWeights)`
- Logique principale : 
  - Vérification du cache TTL (5 minutes)
  - Requête SQL avec priorité sur les règles spécifiques au symbole, puis au marché, puis globales
  - Normalisation des poids TF (somme = 1.0)
  - Fallback vers valeurs par défaut en cas d'erreur DB
- Dependances internes : `utils.db_engine`, `sqlalchemy`
- Parametres de tuning : `_RISK_CACHE_TTL` (300 secondes)