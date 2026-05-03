# Finalize — Tp Coherence Gate

## Fonctionnalite
Le module TP Coherence Gate enforce un ratio de risque-récompense (RR) minimum basé sur des cibles de liquidité à haut temps de frame (HTF) lorsqu'un tag de cohérence (HTF_SOFT/HTF_REQUIRED) est activé. Il ajuste la take_profit pour aligner la stratégie avec des structures de marché à plus long terme, évitant ainsi des RR insuffisants. Ce gate est invoqué après le GATE#1g (ob_stop_gate) et avant le GATE#1a (RR gate) dans le pipeline d'orchestration.

## Aspects techniques
- Type de module : gate
- Inputs : core_packet (contenant entry_price, stop_loss, take_profit, ob_coherence_tag)
- Outputs : Ajustement de take_profit ou rejet avec raison (TP_HTF_MINIMUM_NOT_MET)
- Logique principale : 1. Lit le tag de cohérence 2. Calcule RR minimum 3. Interroge la cible HTF 4. Ajuste TP si nécessaire ou rejette si hors portée
- Dependances internes : ConfidenceEngine, engine SQLAlchemy, utils.logger
- Parametres de tuning : _MIN_RR (HTF_SOFT=2.0, HTF_REQUIRED=2.5), _MAX_RR_ADJUST_CAP=6.0, _DELTA_TP_ADJUSTED=+0.05, _DELTA_TP_RR_FLOOR=-0.05