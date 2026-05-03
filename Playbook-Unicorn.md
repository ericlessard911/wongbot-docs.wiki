# Unicorn

## Fonctionnalite

Le playbook Unicorn détecte des opportunités de trade basées sur une séquence de signaux confluents (sweep, displacement, FVG, pullback). Il cible les scénarios de continuation de tendance en priorisant la validation progressive des niveaux clés. La philosophie d'entrée repose sur la confirmation multi-étapes : un sweep initial, un displacement validé, un FVG comme niveau de validation, et un pullback dans la direction de la tendance.

## Aspects techniques

- Symboles supportés : FOREX/CRYPTO (non spécifié)
- Timeframes supportées : toutes (non spécifié)
- Inputs : sentinel_results, bias, events (PlaybookContext)
- Conditions d'entrée : 
  - Séquence sweep -> displacement -> FVG -> pullback
  - Confiance minimale : 0.40 (partial), 0.75 (confirmed)
  - Direction du pullback doit correspondre au setup (ou être 'unknown')
- Calcul SL/TP : 
  - Bullish : SL = entry - (risk * RR), TP = entry + (risk * RR)
  - Bearish : SL = entry + (risk * RR), TP = entry - (risk * RR)
  - RR cible = 3.0, buffer = 0.02% de l'entry
- Paramètres : 
  - min_confidence_confirmed = 0.75
  - min_confidence_partial = 0.40
  - rr_target = 3.0
  - sl_buffer_pct = 0.02%