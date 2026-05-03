# Sentinel Analysis Audit Logger

## Fonctionnalite

Le module `SentinelAnalysisAuditLogger` enregistre la traçabilité des signaux dans la table `sentinel_analysis_audit`. Il suit les métriques clés : score brut, phase calculée, statut de la porte, décision finale, et vérifie que la phase ne change pas après l'ajustement du gardien (vérification critique). Ce module est invoqué lors de l'analyse des signaux pour auditer le flux de traitement et détecter les anomalies.

## Aspects techniques

- **Type de module** : Orchestrator
- **Inputs** : symbol, timeframe, sentinel_name, raw_score, final_score, phase_calculated, phase_after_guardian, gate_status, take_trade, decision_id, playbook_name, direction, confluence_score, guardian_confidence
- **Outputs** : Enregistrement dans `sentinel_analysis_audit`, statistiques de stabilité de phase
- **Logique principale** : 
  - Insertion des données audit dans la base de données avec vérification de la stabilité de phase
  - Vérification critique que `phase_calculated == phase_after_guardian` (sinon journalisation d'une erreur)
  - Calcul de la stabilité de phase sur 24h via `verify_phase_immutability`
- **Dependances internes** : sqlalchemy, utils.logger, bot_trading.sentinel_analysis_audit
- **Parametres de tuning** : non specifie