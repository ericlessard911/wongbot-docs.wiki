# Playbook Selector

## Fonctionnalite
Le module `playbook_selector` est l'orchestrateur central chargé de sélectionner le meilleur playbook (stratégie) à exécuter en fonction des signaux, de la confluence et des données de marché. Il remplace le système de sélection statique par une approche adaptative basée sur des critères dynamiques (types de patterns, liquidité, confiance du signal). Appelé par les playbooks_v11 et les modules de gestion des décisions, il fournit un payload détaillé avec des raisons de sélection, des scores et une trace d'audit.

## Aspects techniques
- Type de module : orchestrator
- Inputs : signal_data (données du signal), confluence_data (confluence), playbook_data (résultats du playbook), engine (SQLAlchemy), symbol, timeframe, logger, core_packet (bonus RSD_v2.1)
- Outputs : dict avec selected_playbook (nom du playbook), match_score (score de correspondance), score_map_top3 (top 3 candidats), reason_code, message, all_scores (trace d'audit)
- Logique principale : 
  1. Extraction des caractéristiques du signal (pattern, direction, contexte)
  2. Chargement des 54 playbooks actifs depuis la DB
  3. Scoring par correspondance de types de stratégies (pattern, harmonic, liquidity, reversal)
  4. Application de bonus RSD_v2.1 et de pondération de confiance
  5. Sélection du meilleur playbook avec gestion des ex-aequo
- Dependances internes : sqlalchemy, logging, json
- Parametres de tuning : 
  - `epsilon_bonus` (bonus micro basé sur l'ID du playbook)
  - `rsd_bonus` (bonus pour close_15m disponible)
  - `signal_confidence` (pondération selon la force du signal)
