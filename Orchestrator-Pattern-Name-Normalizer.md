# Pattern Name Normalizer

## Fonctionnalite
Le module normalise les noms de patterns (formations techniques) en forme canonique pour garantir la cohérence des signaux. Il est invoqué par les modules de confluence et les playbooks pour standardiser les identifiants avant traitement. Il mappe les variantes de noms vers un dictionnaire central et classe les patterns par catégorie (continuation, reversal, harmonic, liquidity).

## Aspects techniques
- Type de module : orchestrator
- Inputs : chaînes de caractères, dictionnaires contenant 'pattern', 'best_pattern' ou 'name'
- Outputs : nom canonique, nom affichable, catégorie
- Logique principale : 
  1. Conversion en minuscule et remplacement des espaces/traits par underscores
  2. Recherche dans le dictionnaire CANONICAL_PATTERNS
  3. Retourne 'unknown' en cas d'absence
- Dependances internes : CANONICAL_PATTERNS, DISPLAY_NAMES, PATTERN_CATEGORIES
- Parametres de tuning : 
  - CANONICAL_PATTERNS (dictionnaire de mapping)
  - DISPLAY_NAMES (mappage vers noms affichables)
  - PATTERN_CATEGORIES (groupement par catégories)