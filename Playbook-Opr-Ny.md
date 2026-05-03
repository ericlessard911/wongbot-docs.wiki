# Opr Ny

## Fonctionnalite

Le playbook détecte un breakout directionnel du range de 30 minutes d'ouverture de la session NY (08:00 EST). Il cible le scénario où une bougie 5 minutes ferme avec son corps entièrement au-dessus du High ou en-dessous du Low du range OPR. La philosophie d'entrée repose sur la validation du breakout avec un SL serré sur la bougie trigger et des TP/BE fixes, optimisant la gestion du risque.

## Aspects techniques

- **Symboles supportés** : FOREX (EUR/GBP/AUD/NZD/CAD/CHF), GOLD (XAUUSD, XAUJPY), SILVER (XAGUSD, XAGJPY), crypto (BTC, ETH, BNB, SOL), et pairs JPY
- **Timeframes** : 5m uniquement (range lu sur 30m)
- **Inputs** : sentinel_results, bias HTF, paramètres de configuration
- **Conditions d'entrée** : corps de la bougie 5m fermée au-delà du range OPR (long si corps > High, short si corps < Low)
- **Calcul SL/TP** : SL = low/high de la bougie trigger, TP = entry + (risk * tp_rr), BE = entry + (risk * be_rr)
- **Paramètres** : tp_rr (2.0), be_rr (1.5), min_rr (1.8), min_range_pct (0.001), max_entry_delay_min (120), session_boost (0.05), htf_boost (0.08), require_htf (False), price_decimals (3)