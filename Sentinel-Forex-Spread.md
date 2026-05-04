# Forex Spread

## Fonctionnalité
Le sentinel Forex Spread détecte la validité des spreads forex et métalliques en comparant le spread effectif (base * multiplier) au seuil acceptable. Il opère en phase de Structure (validation des coûts de trading) et Liquidity (filtrage des spreads anormaux). La direction est toujours 'neutral' car le sentinel ne produit pas de signal directionnel, mais valide la conformité du spread. Les conditions sont :
- bullish : non applicable (pas de logique directionnelle)
- bearish : non applicable
- neutral : si spread effectif ≤ seuil acceptable

## Aspects techniques
- Type : structurel (validation des coûts de trading)
- Inputs : candles, levels DB, htf_bias, autres sentinels
- Outputs : {'direction': 'neutral', 'confidence': 0-1, 'meta': {...}}
- Logique principale : 
  1. Récupère spread réel depuis DB ou defaults
  2. Applique multiplier selon session (Tokyo +30%, Sydney +50%)
  3. Compare à max_acceptable (5.0 pips)
  4. Retourne 'neutral' si acceptable, 'invalid' sinon
- Dépendances : routing_broker_cost_cache, MarketType, signature_enforcer
- Paramètres de tuning : 
  - XAUUSD=0.3 pips
  - XAGUSD=0.05 pips
  - session_tokyo=1.3
  - session_sydney=1.5
- Timeframes supportés : sessions (london, newyork, tokyo, sydney)