# Report

## Fonctionnalite
Le sentinel_report.py est un module de reporting centralisant les donnees de perception, strategie et execution. Il ne detecte pas directement de signaux directionnels (bullish/bearish) mais synthetise l'etat des sentinels, playbooks et governance. Les phases ICT (Structure/Liquidity/Accum/Trap/Expansion) sont observees via les entites sentinels_tracking et range_sweep_displacement_setups. Les conditions declencheuses sont basées sur la distribution des phases sentinels, la confiance collective et l'etat de gouvernance (mood, guardian).

## Aspects techniques
- Type de sentinel : Reporting (structurel / directionnel)
- Inputs : candles, levels DB, htf_bias, autres sentinels (via sentinels_tracking)
- Outputs : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, progression)
- Logique principale : Detection des phases dominantes → calcul de confiance collective → evaluation des conflits et capacite cognitive
- Dependances internes : sentinels_tracking, range_sweep_displacement_setups, mood_manager, guardian_sentinel (non implémentés)
- Parametres de tuning : non spécifiés dans le code
- Timeframes supportés : non spécifiés explicitement