# Liquidity Trap Reversal Entry

## Fonctionnalité
Detecte le pattern "Judas Swing" : prix crée un extremum (trap), reverse brutalement (fakeout), puis recule pour entrée. Cible les scenarios de reversal institutionnels où le smart money provoque un fake move pour piéger les traders retail, puis inverse brutalement. Philosophie d'entrée : piquer le pullback après le fakeout swing.

## Aspects techniques
- Symboles supportés : non specifie
- Timeframes : non specifie
- Inputs : sentinel_results, bias, displacement, bos/choch, mitigation
- Conditions d'entrée : displacement + reversal (bos/choch) + pullback confirmé
- Calcul SL/TP : non specifie
- Paramètres : min_swing_size, min_reversal_pct, min_confidence (dans _DEFAULT_PARAMS et params.get())