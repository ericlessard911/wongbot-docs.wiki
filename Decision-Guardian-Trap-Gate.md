# Guardian Trap Gate

## Fonctionnalite
Le module GuardianTrapGate est un gate de pré-filtrage détectant les pièges de marché avant validation des décisions. Il interrompt les décisions suspectes en les rejetant, retardant ou réduisant leur taille. Intégré entre le générateur de signaux et l'exécuteur, il fournit des codes de raisons canoniques pour le suivi dans la base de données et intègre des retours d'analyse de MetaCluster.

## Aspects techniques
- Type de module : gate
- Inputs : DataFrame OHLCV, vitesse, pression, biais contextuel, payload de décision
- Outputs : payload de décision mis à jour avec statut de gate, raison de rejet, modificateur de risque, notes
- Logique principale : 
  1. Détecte les pièges via ManipulationDetector
  2. Applique des règles de gating (rejet, réduction, retard)
  3. Met à jour les statistiques MetaCluster
- Dependances internes : ManipulationDetector, MetaCluster, reason_codes
- Parametres de tuning : sensitivity (0.5-1.0) dans __init__