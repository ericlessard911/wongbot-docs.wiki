# Transition Detector

## Fonctionnalite

Le module TransitionDetector identifie les régimes de marché (RANGE, TREND, VOL_SPIKE_RANGE, etc.) en analysant l'ADX, la volatilité et la confirmation de BOS. Il route les signaux vers les playbooks appropriés en fonction de la tendance, de la volatilité et de la structure du marché. Invocable par confluence_engine, playbook_engine ou en standalone. Il fournit un état de marché, un biais (BULLISH/BEARISH/NEUTRAL), une confiance et des conseils pour les gates.

## Aspects techniques

- Type : engine
- Inputs : adx_htf, adx_slope_htf, volatility_state, bos_confirmed, trend_dir_htf, bos_direction
- Outputs : state (RANGE/TREND/...), bias, confidence, guardian_hint, debug
- Logique principale : Classe le marché en fonction des seuils ADX, de la volatilité et de la confirmation BOS. Détecte les transitions entre régimes (TREND_TO_RANGE, RANGE_TO_TREND). Calcule des confiances basées sur les paramètres ADX et volatilité.
- Dependances internes : Aucune (module autonome)
- Parametres de tuning : ADX_WEAK=18.0, ADX_STRONG=22.0, SLOPE_EPS=1e-9, ADX_BUILDING_LOW=18.0, ADX_BUILDING_HIGH=22.0