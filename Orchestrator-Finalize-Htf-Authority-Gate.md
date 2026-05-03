# Finalize — Htf Authority Gate

## Fonctionnalite
Le module `htf_authority_gate` est un gate de validation de l'autorité du High Time Frame (HTF) dans les décisions de trading. Il évalue si le trade est aligné avec le régime (tendance/range) et la structure du HTF, en priorisant les données CycleMaster. Il injecte des pénalités logit ou retourne un rejet dur si le trade contredit l'autorité HTF. Appelé en fin de pipeline pour filtrer les trades incohérents avec le contexte de marché.

## Aspects techniques
- Type: gate
- Inputs: `core_packet` (dictionnaire contenant les données de trade, structure, CycleMaster, etc.)
- Outputs: pénalités logit (injectées dans `_confidence_impacts`) ou rejet dur (dict)
- Logique principale:
  1. Extraction de la structure HTF et vérification des swings
  2. Priorité CycleMaster-first avec health checks
  3. Évaluation des règles de premium/discount, intégrité structurelle, et cascade
  4. Injection de pénalités ou rejet si règles violées
- Dependances internes: `_get_structure_data`, `_extract_cyclemaster`, `_check_premium_discount`
- Parametres de tuning:
  - `PARENT_TREND_STRONG` (60.0)
  - `PENALTY_PARENT_WEAK` (-0.25)
  - `PREMIUM_DISCOUNT_TOLERANCE` (0.05)
  - `BONUS_FULL_CASCADE` (+0.10)
  - `REJECT_EXPANSION_AGAINST_TRADE` (False)