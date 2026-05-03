# Helper Loader

## Fonctionnalité
Le module Helper Loader centralise le chargement des helpers (AccumulationContext, Weather, DominantSentinel) dans la chaine confluence. Il fournit un dictionnaire de résultats helpers pour le traitement en cascade. Invoqué par confluence_engine pour enrichir les signaux, par playbook_engine pour les décisions, et en standalone pour l'analyse contextuelle.

## Aspects techniques
- Type de module : loader
- Inputs : symbol (str), current_price (float), context_multitf_confidence (float), verbosity (Verbosity)
- Outputs : Dict[str, Optional[HelperResult]] avec clés 'accumulation', 'weather', 'dominant_sentinel'
- Logique principale : Charge chaque helper avec fail-fast sur erreurs structurelles, retourne None pour erreurs récupérables, avec logging détaillé selon le niveau de verbosity
- Dependances internes : AccumulationContext, market_weather, sentinels_tracking, utils.logger, utils.errors
- Paramètres de tuning : context_multitf_confidence (0-1), verbosity (NORMAL/VERBOSE/TRACE)