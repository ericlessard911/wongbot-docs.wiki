# Multitf Context Loader

## Fonctionnalite
Le module charge le contexte multi-cadence depuis la table candles_multitf et ajuste la confiance du signal en fonction de l'alignement avec la tendance. Il est invoqué par les playbooks pour enrichir les décisions de trading avec des données contextuelles multi-cadence.

## Aspects techniques
- Type de module: loader
- Inputs: symbole (str), données de la table candles_multitf
- Outputs: dict contenant context_score, consensus_bias, poids de cadence, forces d'accumulation/distribution, etc.
- Logique principale:
  - Requête SQL pour charger le contexte le plus récent
  - Ajustement de confiance selon l'alignement entre signal et contexte
  - Calcul de facteur d'ajustement (0.7x-1.2x)
  - Journalisation des étapes
- Dependances internes: utils.db_engine, sqlalchemy
- Parametres de tuning:
  - htf_weight (0.55 par défaut)
  - mtf_weight (0.25 par défaut)
  - ltf_weight (0.20 par défaut)
  - context_score (normalisé 0-1)
  - accum_strength, distrib_strength, pinch_trigger, fear_urgency