# Bpr Retest

## Fonctionnalite
Le playbook détecte les retests structurels d'un Breaker/BPR après un déplacement violent confirmé. Il cible les scénarios de retest dans la zone de liquidité bidirectionnelle institutionnelle (BPR), alignés avec le bias. La philosophie d'entrée repose sur la validation de la structure (MSS/BOS), la force du déplacement (>0.7), et la présence effective du prix dans la zone BPR.

## Aspects techniques
- Symboles supportés : FOREX, METALS, CRYPTO
- Timeframes : non spécifié
- Inputs : sentinel_results, bias, displacement_sentinel, liquidityflow, ifvg
- Conditions d'entrée : BPR.dir == bias_dir, displacement_strength >= 0.7, MSS/BOS alignés, prix dans zone BPR, contexte de liquidité, absence de signaux conflictuels
- Calcul SL/TP : SL = autre côté de la zone BPR ± buffer (0.2%), TP = entry ± (SL_distance * target_rr 1.5)
- Paramètres : min_displacement_strength=0.7, target_rr=1.5, position_size_factor=0.75, sl_buffer_pct=0.002, min_rr=1.0, max_rr=2.0