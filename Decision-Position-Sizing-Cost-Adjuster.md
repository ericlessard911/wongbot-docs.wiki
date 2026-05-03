# Position Sizing Cost Adjuster

## Fonctionnalite
Module de correction de taille de position basé sur le coefficient cost_drag. Réduit la taille de position pour éviter les positions trop importantes sur les setups borderline. Appelé dans le pipeline de décision (decision_engine/RiskManager) pour ajuster la taille de base selon le coût de drag.

## Aspects techniques
- Type: Engine
- Inputs: base_size (float), cost_drag (float), symbol (str), min_size_threshold (float)
- Outputs: (adjusted_size: float, reject_reason: Optional[str])
- Logique principale:
  1. Vérification de base_size > 0
  2. Clamp cost_drag entre 0-1
  3. Calcul de adjusted_size = base_size * cost_drag
  4. Vérification du seuil minimal (min_size_threshold)
  5. Journalisation des ajustements significatifs
- Dependances: logging, typing
- Paramètres de tuning:
  - min_size_threshold (DEFAULT: 0.35)
  - paramètres via params.get()