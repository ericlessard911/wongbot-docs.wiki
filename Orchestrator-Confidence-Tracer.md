# Confidence Tracer

## Fonctionnalite
Le module `ConfidenceTracer` suit les multiplicateurs de confiance à travers l'ensemble du pipeline de décision. Il enregistre les étapes de modification de la confiance, génère des rapports d'audit et fournit des traces structurées pour les prop-firms. Il est invoqué principalement par l'orchestrator lors des checkpoints de confiance et des applications de multiplicateurs.

## Aspects techniques
- Type de module : orchestrator
- Inputs : symbole, timeframe, confiance initiale, raison de modification
- Outputs : trace log (liste de ConfidenceTrace), rapport d'audit JSON
- Logique principale : 
  - Enregistrement des checkpoints de confiance avec multiplicateur
  - Application de multiplicateurs via `apply_multiplier`
  - Génération de résumés et rapports d'audit
- Dependances internes : dataclasses, typing, datetime
- Parametres de tuning : 
  - `CONFIDENCE_REASONS` (dictionnaire de multiplicateurs par raison)
  - `_DEFAULT_PARAMS` (non specifie)
  - `params.get()` (non specifie)
  - variables MAJUSCULES : `CONFIDENCE_REASONS`