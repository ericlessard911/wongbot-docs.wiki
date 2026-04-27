# Catalogue des stratégies

> **Dossier** : `strategies/`\
> Voir aussi : [[Playbooks Catalog]] · [[Strategies Regime Matrix]]

---

## Vue d'ensemble

WongBot dispose de 50+ stratégies modulaires dans `strategies/`. Une **stratégie** est plus granulaire qu'un playbook : elle implémente une logique spécifique (par exemple « divergence RSI sur swing high »), tandis qu'un playbook combine plusieurs stratégies + contexte structurel.

Le `strategy_registry.py` charge dynamiquement toutes les stratégies au démarrage et expose une couche d'adaptation qui les rend appelables par les playbooks.

---

## Familles de stratégies

### Famille SMC structurelle

| Stratégie | Description |
|---|---|
| `bos_continuation_strategy` | Continuation après BOS confirmé |
| `choch_reversal_strategy` | Reversal après CHoCH |
| `mss_validation_strategy` | Validation MSS (Market Structure Shift) |
| `pivot_break_strategy` | Trade sur breakout de pivot |

### Famille Order Block

| Stratégie | Description |
|---|---|
| `ob_proximal_entry_strategy` | Entrée à la ligne proximale d'un OB |
| `ob_mitigation_strategy` | Trade sur mitigation d'OB |
| `breaker_flip_strategy` | Trade sur OB devenu Breaker |

### Famille FVG

| Stratégie | Description |
|---|---|
| `fvg_fill_strategy` | Trade sur fill de FVG |
| `fvg_displacement_strategy` | FVG validé par displacement |
| `ifvg_rejection_strategy` | Rejection sur IFVG |

### Famille Liquidity

| Stratégie | Description |
|---|---|
| `liquidity_sweep_strategy` | Trade post-sweep validé |
| `eqh_eql_target_strategy` | Cible Equal Highs / Equal Lows |
| `pdh_pdl_reaction_strategy` | Réaction sur Previous Day High / Low |

### Famille Momentum

| Stratégie | Description |
|---|---|
| `displacement_momentum_strategy` | Continuation post-displacement |
| `breakout_momentum_strategy` | Momentum sur breakout |
| `volume_climax_strategy` | Trade sur climax de volume |

### Famille Reversal

| Stratégie | Description |
|---|---|
| `divergence_rsi_strategy` | Divergence RSI sur swing |
| `failed_breakout_strategy` | Trade contre un breakout qui échoue |
| `exhaustion_strategy` | Trade sur exhaustion de tendance |

### Famille Patterns

| Stratégie | Description |
|---|---|
| `po3_strategy` | Power of Three (AMD) |
| `judas_pattern_strategy` | Judas Swing pattern |
| `unicorn_strategy` | Setup Unicorn (Sweep + FVG + MSS) |

### Famille Indicateurs

| Stratégie | Description |
|---|---|
| `rsi_divergence_strategy` | Divergence RSI |
| `ema_cross_strategy` | Croisement EMA |
| `adx_filter_strategy` | Filtre ADX (trend strength) |
| `macd_signal_strategy` | Signal MACD |

### Famille Session

| Stratégie | Description |
|---|---|
| `london_killzone_strategy` | Setups London Kill Zone |
| `ny_killzone_strategy` | Setups New York Kill Zone |
| `asian_range_strategy` | Trade sur range asiatique |

---

## Régimes de marché et stratégies

Chaque stratégie déclare le(s) régime(s) où elle est pertinente. La matrice complète : [[Strategies Regime Matrix]].

---

## Discoverabilité

Le `strategy_registry.py` charge toutes les stratégies au démarrage selon le pattern :

```python
# strategies/my_strategy.py
STRATEGY_NAME = "my_strategy"
SUPPORTED_REGIMES = ["TREND", "RANGE"]
SUPPORTED_TIMEFRAMES = ["5m", "15m"]

def evaluate(context: dict) -> dict:
    """Retourne {direction, score, confidence, metadata} ou None."""
    ...
```

Une stratégie qui ne respecte pas ce contrat est ignorée au chargement, sans bloquer le système.
