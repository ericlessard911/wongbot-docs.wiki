# Accum Orderflow

## Fonctionnalite

Ce playbook capte les signaux d'accumulation et order_flow_sentinel en phase ACCUMULATION. Il cible les entrées sur des consolidations/ranges avec détection de flux institutionnel. La philosophie d'entrée repose sur la confirmation de la zone de demande/offre par le flux institutionnel, avec un retrait vers la zone clé.

## Aspects techniques

- Symboles supportés : FOREX, METALS (non spécifié)
- Timeframes : setup [5m, 15m], execution [15m, 30m]
- Inputs : sentinel_results, bias, zh_context, prix actuel
- Conditions d'entrée : zone_proximity_max_pct ≤ 0.005, zh_bias aligné, tds ≥ 0.98, min 2 engines alignés
- Calcul SL/TP : SL basé sur la zone la plus proche + buffer (0.003), TP = SL * target_rr (2.0)
- Paramètres : min_signal_confidence=0.55, min_engines_aligned=2, min_zh_strength=20, min_tds=0.98, max_zone_proximity_pct=0.005, target_rr=2.0, min_rr=1.5, sl_buffer_pct=0.003