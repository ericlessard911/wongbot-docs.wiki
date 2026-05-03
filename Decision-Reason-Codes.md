# Reason Codes

## Fonctionnalite
Ce module fournit un systeme centralise de codes de raison pour qualifier les decisions de trade (acceptees ou rejettées). Il assure que chaque decision dispose d'un code de raison + message traduit, permettant de tracer les motifs de rejet/acceptation. Les codes sont categorises en deux types : ceux liés à la validite du signal (rejets internes) et ceux liés aux limites du bot (annonces utilisateur).

## Aspects techniques
- Type de module : resolver
- Inputs : code de raison (str), langue (fr/en)
- Outputs : message localise (str)
- Logique principale :
  - Recherche du code dans le dictionnaire CODES
  - Retourne le message correspondant à la langue demandee
  - Gere les codes inexistantes en retournant SYSTEM_ERROR
- Dependances internes : CODES (dictionnaire principal), code_category()
- Parametres de tuning : Aucun parametre dans _DEFAULT_PARAMS, params.get() ou variables MAJUSCULES