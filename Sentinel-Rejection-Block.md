# Rejection Block

## Fonctionnalite

Le sentinel Rejection Block detecte les zones de rejet (TRAP) dans le marché, caracterisees par une action de prix qui refuse un niveau clé. Il identifie ces zones en analysant les bougies, les niveaux clés et les patterns de retest. Le phase associee est TRAP, indiquant un potentiel rebond ou inversion. Les conditions declenchant bullish, bearish ou neutral sont basees sur:

- Le check de displacement (mouvement en direction opposee au prix)
- La taille de la moustache (wick) par rapport au corps de la bougie
- La proximite avec les niveaux clés du marché

Le sentinel produit un signal directionnel avec une confiance calculée via un systeme de scoring combinant ces criteres.

## Aspects techniques

- **Type de sentinel**: Structurel
- **Inputs**: Donnees de bougies, niveaux DB, htf_bias, autres sentinels
- **Outputs**: Direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase_state, role_hints)
- **Logique principale**:
  1. Detection des bougies de rejet via displacement et wick ratios
  2. Scoring combine wick ratios, displacement, et proximite niveaux
  3. Determination de la phase_state (TRAP_RETESTING/CONFIRMED)
  4. Calcul de la confiance avec decalage temporel
- **Dependances internes**: VolatilityManager, autres sentinels, levels DB
- **Parametres de tuning**:
  - lookback_bars
  - min_wick_body_ratio
  - displacement_atr
  - signature_min_score
  - decay_k
- **Timeframes supportes**: Tous les timeframes avec filter explicite dans le code