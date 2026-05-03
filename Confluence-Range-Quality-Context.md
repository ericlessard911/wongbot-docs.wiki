# Range Quality Context

## Fonctionnalite

Module de contexte qui mesure la qualite d'une expansion de range sur les N dernieres bougies. Il determine si le mouvement courant represente une vraie expansion (bullish/bearish) ou du bruit. Fonctionne en tant que qualificateur contextuel dans la chaine confluence (input -> traitement -> output), utilise par confluence_engine, playbook_engine et en standalone pour analyser les patterns de prix.

## Aspects techniques

- Type de module: context-builder
- Inputs: DataFrame historique, parametre lookback
- Outputs: score 0..1, direction (bullish/bearish/neutral), flag expanding, range_high/range_low
- Logique principale:
  1. Calcul range_high/range_low sur lookback periode
  2. Compare prix actuel aux bornes du range
  3. Calcule score proportionnel a l'ecart
  4. Determine direction et statut d'expansion
- Dependances internes: pandas
- Parametres de tuning: lookback (par defaut 20)