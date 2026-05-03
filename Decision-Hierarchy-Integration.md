# Hierarchy Integration

## Fonctionnalite

Le module Hierarchy Integration est responsable de la validation hiérarchique des décisions finalisées avant leur exécution. Il filtre les signaux qui ne passent pas les validations hiérarchiques, ajuste les tailles de position en fonction des confirmations de cadence temporelle (TF), et assure une entrée unique par symbole. Ce module est invoqué après l'étape orchestrator_finalize et avant l'exécution des ordres.

## Aspects techniques

- **Type de module**: Orchestrator
- **Inputs**: Décisions finalisées (symbol, timeframe, pricing, analyses TF)
- **Outputs**: Décisions validées (avec ajustements de position), rejets avec raisons, ajustements de taille de position
- **Logique principale**: 
  1. Préparation des signaux depuis orchestrator_core
  2. Validation hiérarchique multi-TF
  3. Gestion des positions ouvertes et ajustements de taille
  4. Suppression des doublons multi-TF lors d'une position ouverte
- **Dépendances internes**: utils.logger, utils.db_engine, utils.position_pnl_calculator, decision.multi_timeframe_hierarchy
- **Paramètres de tuning**: direction_confidence_modifier (dans prepare_signal_for_hierarchy), min_profit_usd (dans should_replace_open_position)