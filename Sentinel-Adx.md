# Adx

## Fonctionnalite

Le sentinel ADX détecte la force et la direction de la tendance en analysant l'ADX (Average Directional Index) et les indicateurs de force (+DI/-DI). Il opère en phase de STRUCTURE (expansion/accumulation) en fonction du seuil ADX. Bullish si +DI - -DI > di_spread_epsilon, bearish si -DI - +DI > di_spread_epsilon, neutral sinon. Il fournit un contexte pour les playbooks ICT comme counter_trend_ifvg ou bos_continuation.

## Aspects techniques

- Type: structurel
- Inputs: candles, levels DB, htf_bias, autres sentinels
- Outputs: direction (bullish/bearish/neutral), confiance (0-1), meta keys
- Logique: calcul ADX -> scoring -> direction (spread DI + ADX seuils) -> ajustement fraîcheur tendance
- Dependances: market_filter, levels DB, autres sentinels
- Paramètres: adx_period, strong_trend_threshold, moderate_trend_threshold, di_spread_epsilon (dans _DEFAULT_PARAMS)
- Timeframes: filter explicite dans le code (5m, 1h, 4h)

## Mises à Jour de Sûreté (23 Juin 2026)

### Résolution du Conflit d'État (`self.state` -> `self.trend_state`)
Lors d'un audit de robustesse de la boucle d'évaluation, une faille critique de collision de variables a été identifiée et corrigée :
- **Le Conflit :** La classe mère `BaseContextSentinel` écrase périodiquement la variable d'instance `self.state` avec la chaîne de caractères `"running"` pendant l'exécution. Or, `ADXSentinel` utilisait initialement cette même variable `self.state` comme un dictionnaire de session pour traquer l'âge de la tendance (`bars_in_trend`, `bars_in_strong`). Cela causait un crash immédiat avec l'erreur `TypeError: 'str' object does not support item assignment`.
- **La Correction :** Toutes les variables internes de suivi de session de l'ADX ont été renommées et isolées proprement sous **`self.trend_state`**, éliminant tout risque de collision avec la classe mère.

### Méthodologie de Test d'Essence
L'essence algorithmique d'ADX a été validée via le framework de test d'essence déterministe (`run_all_sentinels.py`). Soumis à un mouvement de tendance haussière parabolique simulé de 120 bougies, le signal ADX a répondu avec une conformité de 100% (Statut: `OK`, Direction: `bullish`, Confiance élevée stable).
