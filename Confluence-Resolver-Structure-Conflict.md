# Resolver — Structure Conflict

## Fonctionnalite

Le module Structure Conflict Resolver résout les conflits entre signaux BOS (continuation) et CHoCH (reversal) à travers plusieurs horizons temporels. Il est utilisé dans la chaine confluence pour prioriser les signaux en fonction de leur force, de leur fraîcheur et de leur cohérence contextuelle. Invocable par confluence_engine, playbook_engine ou en standalone pour analyser les conflits structurels.

## Aspects techniques

- Type de module: resolver
- Inputs: signals_by_tf (dictionnaire de signaux par horizon temporel)
- Outputs: rapport de conflit avec score, raison, pénalités et preuves
- Logique principale:
  1. Filtrage des signaux valides par force et fraîcheur
  2. Calcul de scores pondérés par horizon temporel
  3. Comparaison des dominances BOS/CHoCH avec correction de fraîcheur
  4. Application de pénalités selon le type de conflit
- Dependances internes: modules confluence/structure_conflict_resolver.py
- Parametres de tuning:
  - min_delta_to_decide
  - min_abs_score
  - max_age_bars
  - htf_set, mtf_set, ltf_set
  - use_breaker_tiebreak
  - breaker_bonus
  - allow_continuation_penalty