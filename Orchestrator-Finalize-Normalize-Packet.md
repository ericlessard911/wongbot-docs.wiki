# Finalize — Normalize Packet

## Fonctionnalite
Le module `normalize_packet` normalise le packet principal (core_packet) en un format cohérent avant de le transmettre aux étapes suivantes du pipeline. Il assure la structure unifiée des données, gère les synthétisations de playbook, récupère les données de pricing manquantes, et définit l'éligibilité à la négociation. Ce module est invoqué par `normalize_core_packet` qui orchestre l'ensemble des transformations.

## Aspects techniques
- **Type de module** : orchestrator
- **Inputs** : dictionnaire `core_packet` contenant les données brutes des signaux et des décisions
- **Outputs** : dictionnaire normalisé avec des clés cohérentes (status, playbook, confidence, trade_eligibility, etc.)
- **Logique principale** :
  - Fusion des sous-objets de décision
  - Création de playbooks synthétiques si les données manquent
  - Validation géométrique des paramètres de risque
  - Hoisting de la confiance (`confidence`) vers le niveau racine
  - Définition de l'éligibilité à la négociation
- **Dépendances internes** : `utils.logger`, `playbook_engine`, `sentinels_tracking`
- **Paramètres de tuning** :
  - `AGGR_SYNTHETIC_ENABLED` (booléen contrôlant les synthétisations)
  - `risk_pct` (taux de risque par marché)
  - `rr_min` (ratio risque-récompense minimal)
  - `confidence` (confiance finale après hoisting)
