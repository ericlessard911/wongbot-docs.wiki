# Engine

## Fonctionnalite

Le module confluence_engine est le cerveau de la phase de confluence dans la chaîne de traitement des signaux. Il intègre les résultats des signaux (sentinels) en combinant des poids normalisés, des contextes multi-cadres temporels (MultiTF), et des résolveurs de conflits (structure/risque). Il produit un score global, un biais (bullish/bearish/neutral) et des informations contextuelles pour guider les décisions de trading. Ce module est invoqué par le playbook_engine pour pondérer les signaux, par le module confluence_engine lui-même pour le traitement principal, et en mode standalone pour l'analyse contextuelle.

## Aspects techniques

- Type: **engine**
- Inputs: résultats de signaux (signal_results), contexte dict, batch de sentinels
- Outputs: score normalisé, dict de contexte, décision enrichie avec biais et confiance
- Logique principale:
  1. Charge le contexte MultiTF (1d/4h/1h/15m) depuis la DB avec cache TTL
  2. Normalise le contexte en combinant accumulation/distribution/pinch/fear avec des poids hiérarchiques
  3. Applique les poids de confluence (ICT=0.22, PO3=0.24, structure=0.24, context=0.30)
  4. Résout les conflits structure/risque via un gate unifié (REJECT/HOLD/ALLOW_WITH_PENALTY)
  5. Sauvegarde le contexte consolidé dans candles_multitf pour le playbook_engine
- Dependances internes: ICTBias, helper_loader, conflict_resolvers (structure/risk), derivatives_confluence_bridge
- Paramètres de tuning:
  - CONFLUENCE_WEIGHTS (ICT=0.22, PO3=0.24, structure=0.24, context=0.30)
  - TF_HIERARCHY (1d=4.0, 4h=2.0, 1h=1.0, 15m=0.5, 5m=0.25)
  - CACHE_TTL (60s)
  - smoothing_alpha (non spécifié)
  - use_smoothing (non spécifié)
  - include_delta (non spécifié)