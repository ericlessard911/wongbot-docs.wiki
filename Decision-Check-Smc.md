# Check Smc

## Fonctionnalite
Le module `check_smc.py` est un gate de validation de structure marché (SMC) utilisé dans la pipeline de décision du bot. Il vérifie que les entrées de trade respectent la structure du marché en interrogeant la table `market_structure`. Son rôle est de bloquer les trades contre-tendance dans un marché clair (trend_strength ≥ 50), d'ajouter des warnings pour les entrées en dehors des zones de swing, et de calculer un multiplicateur de confiance basé sur la structure. Il est invoqué avant l'exécution de trade via `validate_smc_structure()`.

## Aspects techniques
- **Type** : Gate
- **Inputs** : symbol, timeframe, direction, entry_price, engine, logger
- **Outputs** : (is_valid: bool, reason: str, structure_data: dict)
- **Logique principale** : 1) Interroge `market_structure` pour vérifier la direction du marché. 2) Veto si trade contre-tendance dans un marché clair. 3) Ajoute des warnings pour les entrées en dehors des zones de swing. 4) Calcule un multiplicateur de confiance basé sur la force du trend et le type de structure.
- **Dependances internes** : sqlalchemy, logging, utils.db_engine, utils.logger
- **Parametres de tuning** : `_DEFAULT_PARAMS` (non spécifié), `params.get()` (non spécifié), variables MAJUSCULES : `SMC_VALIDATION_GATE_VERSION` (non trouvé dans le code)