# Finalize — News Blackout Gate

## Fonctionnalite
Le module implemente un gate de blocage des trades pendant les evenements economiques a impact elevé (LETHAL/CRITICAL). Il bloque toutes les operations (crypto/forex/métaux) pendant +/-15min avant/apres ces evenements. Invoque apres le gate#0 (mood_veto) et avant gate#1 (precheck) dans la pipeline.

## Aspects techniques
- Type: gate
- Inputs: horloge UTC, calendrier economique PROPFIRM_CRITICAL_EVENTS
- Outputs: tuple (is_active, event_name, event_dict)
- Logique principale:
  1. Parcours tous les evenements critiques
  2. Verifie si l'evenement est dans la fenetre de blocage
  3. Retourne True si un evenement valide est detecte
- Dependances: utils.logger, utils.economic_calendar
- Parametres de tuning:
  - BLACKOUT_BEFORE_MIN (15)
  - BLACKOUT_AFTER_MIN (15)