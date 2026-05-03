# Sweep Ifvg Liquidity

## Fonctionnalite

Ce playbook identifie des patterns de reprise après une rupture de niveau clé (sweep). Il cible les scenarios de retest de zones de résistance/support inversées (IFVG) en tant que zones d'entrée. La philosophie d'entrée repose sur la confirmation de l'inversion du mouvement via un IFVG touché et clôturé, avec un objectif de liquidité opposé (BSL pour bullish, SSL pour bearish).

## Aspects techniques

- Symboles supportés : non spécifié
- Timeframes requises : non spécifié
- Inputs : sentinel_results (liste d'événements), bias (orientation globale)
- Conditions d'entrée : 
  - Sweep (rupture de niveau) détecté
  - IFVG inversé confirmé (touché et clôturé)
  - Liquidity target (BSL/SSL) en visée
- Calcul SL/TP : 
  - SL = prix d'entrée - (buffer % de la plage * prix d'entrée)
  - TP = prix du liquidity target
- Paramètres : 
  - max_bars_sweep_to_ifvg (40)
  - max_bars_ifvg_to_target (80)
  - min_ifvg_score (0.55)
  - rr_min_expected (2.0)
  - sl_buffer_pct_of_range (0.20)
  - require_choch (False)
  - require_fvg_displacement (True)