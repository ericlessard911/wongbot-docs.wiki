# Neural Feedback Loop

## Fonctionnalite
Le module Neural Feedback Loop apprend à partir des résultats des trades pour optimiser l'impact du poids des structures âgées. Il enregistre les retours des trades fermés, calcule l'impact du PnL par rapport à la confiance, ajuste les multiplicateurs en fonction de la corrélation et alimente le DecisionEngine pour les ajustements futurs. Ce module est invoqué lors de la fermeture d'un trade pour enregistrer les retours et mettre à jour les multiplicateurs.

## Aspects techniques
- Type de module : orchestrator
- Inputs : identifiant du trade, symbole, timeframe, âge de la structure, confiance originale, confiance pondérée, niveau de pondération, PnL en pourcentage, excursion favorable maximale, excursion adverse maximale, trade gagnant
- Outputs : enregistrements de retour, multiplicateurs ajustés
- Logique principale : 1. Enregistre les retours des trades fermés 2. Calcule la qualité du résultat 3. Détermine si la pondération a été bénéfique 4. Stocke les retours dans MetaCluster 5. Met à jour les multiplicateurs en fonction des retours
- Dependances internes : MetaCluster, db_engine, config
- Parametres de tuning : neural_learning_rate (dans config), multiplier_adjustments (variable MAJUSCULE)