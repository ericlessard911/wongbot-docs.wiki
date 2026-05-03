# Playbook Signature

## Fonctionnalite
Le module `playbook_signature.py` est l'orchestrateur central des signatures de découvertes et des décisions de gates dans WongBot. Il garantit que chaque décision de trading doit être validée par un playbook spécifique (ex: PO3, WedgeDetector, 4HOpen). Les signatures contiennent des codes de règles canoniques, des confidences, et des détails de confluence pour assurer la traçabilité et la validation des décisions.

## Aspects techniques
- Type de module : Orchestrator
- Inputs : Décisions brutes (raw_decision), contexte, règles de validation
- Outputs : Objets `PlaybookSignature`/`ContextGateSignature` avec codes de règles, confiances, et métadonnées
- Logique principale :
  1. Validation stricte des signatures de playbook (aucun "UNKNOWN")
  2. Normalisation des codes de règles via `normalize_rule_codes`
  3. Fallback chaîné pour détecter le playbook et le pattern_name
  4. Vérification de la confiance (min 0.3)
- Dependances internes : `RuleRegistry`, `normalize_rule_codes`, `PlaybookSignature`
- Parametres de tuning :
  - `_DEFAULT_PARAMS` : non spécifié
  - `params.get()` : non spécifié
  - Variables MAJUSCULES : `RuleCode` (enum)