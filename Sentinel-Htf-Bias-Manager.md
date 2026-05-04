# Htf Bias Manager

## Fonctionnalite

Le sentinel HTF Bias Manager détecte la direction du marché (bullish/bearish/neutral) à partir de la structure du marché à haut temps (HTF) et des indicateurs SMA (Simple Moving Average). Il analyse les structures de marché comme les Higher Highs/Lows (BOS/CHOCH) et les crossovers SMA pour identifier la tendance. Ce sentinel opère en phase de Structure et de Liquidity, avec des conditions basées sur la présence de swing highs/lows valides et les relations entre les moyennes mobiles.

Les conditions de déclenchement sont :
- Bullish : Higher Highs + Higher Lows (BOS) ou SMA5 > SMA10
- Bearish : Lower Highs + Lower Lows (CHOCH) ou SMA5 < SMA10
- Neutral : Structures ambigües ou crossovers neutres

## Aspects techniques

- Type : directionnel
- Inputs : candles HTF, sentinels BOS/CHOCH, données levels DB
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (status, reason, source)
- Logique principale : 1. Vérification du gate Guardian (bloque si système non opérationnel) → 2. Analyse structure HTF (BOS/CHOCH) → 3. Fallback SMA si structure indéterminée
- Dependances internes : sentinels Guardian, BOS, CHOCH, engine DB
- Paramètres de tuning : _cache_ttl (30s), _DEFAULT_PARAMS (non spécifié), variables MAJUSCULES (aucune)
- Timeframes supportés : 4h (par défaut), configurable via __init__