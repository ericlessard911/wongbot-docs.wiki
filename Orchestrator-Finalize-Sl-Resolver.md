# Finalize — Sl Resolver

## Fonctionnalite
Le module `sl_resolver.py` est un résolveur de stop-loss (SL) central dans la gestion des ordres de trading. Il remplace la logique V1 par une approche déclarative où chaque acteur du pipeline émet une proposition SL (STRUCTURAL ou FRICTIONAL). Le résolveur applique une politique (par défaut : `widest_structural_then_friction`) pour choisir le SL final, en recalculant le ratio de risque (RR) et en vérifiant les seuils minimaux. Ce module est invoqué via l'API `resolve_sl()` lors de la finalisation des décisions de trading.

## Aspects techniques
- **Type** : Resolver
- **Inputs** : prix d'entrée, direction, take-profit, liste de propositions SL (SLProposal)
- **Outputs** : SLResolution (valeur SL finale, type gagnant, source, RR recalculé, acceptation, raisons de rejet)
- **Logique principale** :
  1. Filtrage des propositions valides par type (STRUCTURAL/FRICTIONAL)
  2. Application de la politique `widest_structural_then_friction` pour choisir le SL
  3. Vérification du RR minimaux et de la validité géométrique
- **Dependances internes** : SLProposal, SLResolution, _is_valid_geometry, _widest, _summarize
- **Parametres de tuning** : POLICY_DEFAULT (stratégie par défaut), _FALLBACK_MIN_RR (seuil RR minimaux), _DIST_EPS (epsilon pour comparaison de distances)