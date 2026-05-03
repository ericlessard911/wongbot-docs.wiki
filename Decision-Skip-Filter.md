# Skip Filter

## Fonctionnalite
Module final de filtrage des signaux avant le vote de décision. Empêche les signaux marqués comme "skipped" par les sentinels d'influencer les décisions. Invoqué après le confluence engine pour nettoyer les entrées avant le traitement des playbooks.

## Aspects techniques
- Type: **gate**
- Inputs: symbol, timeframe, module_name, lookback_minutes
- Outputs: dict avec "skipped": bool, raison, code, timestamp ou None
- Logique principale:
  1. Requête SQL pour vérifier les signaux marqués comme skipped
  2. Ajoute des flags _FILTERED_BY_SKIP aux résultats de l'orchestrateur
  3. Retourne None si aucun skip détecté
- Dependances: engine_sqlalchemy, logger, utils.db_engine
- Paramètres de tuning: lookback_minutes (dans _DEFAULT_PARAMS)