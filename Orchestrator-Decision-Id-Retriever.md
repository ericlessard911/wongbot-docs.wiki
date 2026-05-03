# Decision Id Retriever

## Fonctionnalite
Le module récupère le decision_id d'une décision validée pour être annoncée. Il filtre les décisions selon des critères stricts (take_trade=True, gate_status='accepted', confidence>0.50). Ce module est invoqué par les composants nécessitant d'identifier publiquement une décision validée (ex: annonces, reporting).

## Aspects techniques
- Type de module: Orchestrator
- Inputs: symbol (str), timeframe (str)
- Outputs: int (decision_id) ou None
- Logique principale:
  1. Connexion à la DB via get_engine()
  2. Requête SQL filtrant les décisions validées
  3. Retour du dernier ID valide trouvé
  4. Gestion des erreurs avec logging
- Dependances internes: sqlalchemy, utils.db_engine, logging
- Parametres de tuning: _DEFAULT_PARAMS (non spécifié), params.get() (non spécifié), variables MAJUSCULES (non spécifié)