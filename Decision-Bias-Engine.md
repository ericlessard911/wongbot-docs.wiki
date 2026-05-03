# Bias Engine

## Fonctionnalite
Le module Bias Engine convertit les signaux bruyants des sentinels et du confluence en une direction de biais autoritaire. Il agit comme un filtre central dans la pipeline de décision, produisant un audit traceable pour les gates et la base de données. Son rôle principal est de générer une direction de biais cohérente en s'appuyant sur des seuils de confiance et des règles de contradiction, tout en évitant les trades aléatoires en cas de manque de conviction.

## Aspects techniques
- Type de module: engine
- Inputs: signaux des sentinels, confluence, paramètres de biais
- Outputs: direction de biais (long/short/none), audit contextuel (raison, contradiction index)
- Logique principale:
  1. Calcul du score dominant et de l'index de contradiction
  2. Application des seuils de confiance et de contradiction
  3. Gestion des overrides des playbooks
  4. Stockage des biais HTF pour l'héritage LTF
- Dependances internes: utils.logger, utils.parameter_loader, DB engine singleton
- Parametres de tuning:
  - bias_min_dominant_score
  - bias_max_contradiction_index
  - bias_support_min_confidence
  - bias_htf_ttl_seconds
  - bias_pb_override_max_contradiction
  - bias_vol_adj_low/high
  - db_fallback_lookback_*