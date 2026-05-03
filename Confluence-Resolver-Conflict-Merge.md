# Resolver — Conflict Merge

## Fonctionnalite

Ce module fusionne les rapports de conflits "risk" et "structure" (résolveurs de conflits) en un paquet unifié. Il joue le rôle de pont dans la chaîne confluence en synthétisant les décisions de deux sources distinctes. Invocable par confluence_engine (pour traiter les conflits entre signaux), playbook_engine (pour enrichir les décisions) ou en mode standalone lors de tests locaux.

## Aspects techniques

- Type de module : resolver
- Inputs : signal_results (dict), context dict, batch de sentinels
- Outputs : score (float), dict augmenté avec décision fusionnée, raison_code synthétisé
- Logique principale : 
  1. Fusion des actions (plus restrictive l'emporte)
  2. Calcul de continuation_confidence_multiplier = min(risk, structure)
  3. Concaténation des raisons si HOLD
  4. Mise en forme de reason_text bilingue
  5. Agrégation des preuves par module
- Dependances internes : modules confluence/ (ex: conflict_resolvers)
- Parametres de tuning : non specifie