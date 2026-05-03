# Smt Execution

## Fonctionnalite

Ce playbook valide les signaux SMT (Smart Money Technique) en analysant les divergences entre paires corrélées, les corrélations du DXY, et la volatilité ATR. Il cible les scénarios de trade à fort potentiel de profit en priorisant les divergences inverses du Dollar Index (DXY) et les sessions de marché propices (LONDON, NEW_YORK, OVERLAP). La philosophie d'entrée repose sur la confirmation de la divergence SMT, l'alignement avec le DXY, et la gestion rigoureuse du risque/récompense (RR).

## Aspects techniques

- Symboles supportés : FOREX/CRYPTO (non spécifié)
- Timeframes supportées : requises (non spécifié)
- Inputs : sentinel_results, bias, market_data, session_sentinel
- Conditions d'entrée : divergence SMT confirmée, alignement DXY, volatilité ATR > 0
- Calcul SL/TP : SL = point de divergence SMT ou ATR*1.5, TP = niveau de liquidité ou ATR*2.5, RR = récompense/risque
- Paramètres : RR_FLOOR, MIN_CONFIDENCE, MAX_SPREAD_RATIO, SMT_DIVERGENCE_THRESHOLD, VALID_SESSIONS