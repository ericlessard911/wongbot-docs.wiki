# Volume Climax

## Fonctionnalite

Le sentinel Volume Climax détecte les événements de climax de volume (selling / buying climax) en analysant le volume et les extrêmes de prix. Il identifie des phases ICT comme TRAP (pour buying climax, signifiant un épuisement de distribution) ou ACCUMULATION (pour selling climax, signifiant une opportunité d'accumulation). Les conditions de déclenchement sont :

- **bullish** : buying_climax détecté avec un changement de prix significatif (+deadzone_pct)
- **bearish** : selling_climax détecté avec un changement de prix significatif (-deadzone_pct)
- **neutral** : absence de volume climax, prix non à l'extrême, ou action de prix non alignée

## Aspects techniques

- **Type** : structurel
- **Inputs** : candles, levels DB, htf_bias, autres sentinels
- **Outputs** : direction (bullish/bearish/neutral), confiance (0-1), meta keys (phase, pattern_name)
- **Logique principale** : calcul des métriques de volume → vérification de l'extrême de prix → classification du climax → scoring basé sur le volume_ratio et le changement de prix → pondération par âge
- **Dependances internes** : SentinelWeightingAdapter, market_filter, SignatureEnforcer
- **Parametres de tuning** : lookback_bars, volume_extreme_threshold, volume_sustained_threshold, price_percentile_high, price_percentile_low, deadzone_pct, signature_min_score
- **Timeframes supportes** : tous (filter explicite dans le code)