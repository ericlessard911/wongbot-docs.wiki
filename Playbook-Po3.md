# Po3

## Fonctionnalite

Le playbook Po3 détecte le pattern "Power Of 3" (ICT) pour identifier des opportunités d'entrée en marché. Il cible les scénarios de continuation ou de réversal fortement structurés, en priorisant les signaux de confluence entre plusieurs indicateurs. La philosophie d'entrée repose sur la validation de la structure du pattern, du bias du marché et de la cohérence avec le contexte macro (notamment le trend BTC pour les actifs non crypto).

## Aspects techniques

- Symboles supportés : Forex (XAUUSD, XAGUSD, etc.), indices (SPX500, NAS100), métaux (XPDUSD, XPTUSD) ; crypto exclue sauf paires BTC/USD
- Timeframes supportées : tout timeframe valide (ex: 15m dans les tests)
- Inputs : sentinel_results, bias, contexte de confluence
- Conditions d'entrée : detection du pattern Power Of 3 complet avec confiance > 0, direction bull/bear, et alignement avec le trend BTC (sauf pour crypto)
- Calcul SL/TP : formules vues dans build_po3_entry_plan (non spécifiées ici)
- Paramètres : _DEFAULT_PARAMS de default_po3_config et paramètres passés dans ctx