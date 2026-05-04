# Guardian

## Fonctionnalite

Le sentinel Guardian surveille l'etat cognitif du systeme (MetaCluster) et emet des signaux directionnels (neutral/caution/blocked) en fonction de la lucidite et du stress_index. Il opererait dans la phase Structure en detectant des anomalies de coherence systemique.

Le signal bullish est declenche quand la lucidite est > min_lucidity et le stress < high_stress. Le signal bearish est declenche quand la lucidite < min_lucidity et le stress > critical_stress. Le signal neutral est retourné par defaut quand aucun seuil n'est depassé.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : données MetaCluster, seuils dynamiques depuis module_tuning, autres sentinels
- Outputs : direction (neutral/caution/blocked), confiance (0.0-1.0), meta keys (penalties, thresholds)
- Logique principale : detection des seuils -> calcul des penalites -> determination du status final (BLOCKED/CAUTION/neutral)
- Dependances internes : MetaCluster, module_tuning, GuardianHistoryTracker
- Parametres de tuning : critical_stress_threshold, high_stress_threshold, min_lucidity_threshold, etc. (dans _DEFAULT_PARAMS)
- Timeframes supportes : filtrage via market_type_filter decorator