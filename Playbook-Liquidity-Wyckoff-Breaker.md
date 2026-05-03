# Liquidity Wyckoff Breaker

## Fonctionnalite

Ce playbook detecte les ruptures de zones de liquidity void (FVG) confirmees par des patterns Wyckoff (accumulation/distribution) et un shift de structure de marche (MSS). Il cible les scenarios de trend reversal sur des structures HTF (4H/1D) avec des triggers LTF (15m/1h). La philosophie d'entree repose sur la confirmation simultanee de : (1) un void de liquidity, (2) un sweep de prix vers une borne, (3) un shift de structure de marche, et (4) la formation d'un Breaker Block.

## Aspects techniques

- Symboles supportes : non specifie
- Timeframes : HTF (4H/1D) + LTF (15m/1h)
- Inputs : sentinel_results, bias, market_structure, fvg_zones, breaker_blocks
- Conditions d'entree : FVG actif sur HTF, sweep Wyckoff sur LTF, MSS confirmee, Breaker Block proche du prix actuel
- Calcul SL/TP : SL = BB extreme - 0.25*ATR (bearish), TP = 50% FVG level ou target_rr=2.8x risque
- Parametres : min_confidence=0.60, min_rr=2.0, htf_structure_tf=4h, ltf_trigger_tf=15m, fvg_eq_pct=0.50, bb_entry_pct=0.50, bb_sl_buffer_atr=0.25