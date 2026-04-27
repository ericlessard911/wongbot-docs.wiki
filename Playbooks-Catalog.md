# Catalogue des playbooks

> Voir aussi : [[Playbooks Overview]] · [[PlaybookEngine T3]] · [[ICT SMC Reference]]

---

## Familles de playbooks

WongBot dispose de 25+ playbooks regroupés en familles thématiques.

### Famille SMC Scalp

| Playbook | Description |
|---|---|
| `smc_scalp_intraday` | Scalp intraday 5m/15m basé sur structure SMC + RSI |
| `smc_scalp_aggressive` | Variante plus agressive avec confluence partielle |
| `smc_continuation` | Continuation post-BOS dans un trend établi |

### Famille FVG

| Playbook | Description |
|---|---|
| `fvg_playbook` | Entrée sur FVG actif avec displacement validé |
| `ifvg_continuation` | Continuation après FVG inversé |
| `sweep_ifvg_liquidity` | Sweep + IFVG comme zone de rejection |

### Famille OB / Mitigation

| Playbook | Description |
|---|---|
| `ote_confluence` | OTE + confluence multi-pilier |
| `ob_retest_playbook` | Retest d'un Order Block confirmé |
| `breaker_retest_playbook` | Retest d'un Breaker Block (OB flippé) |

### Famille Sweep / Liquidity

| Playbook | Description |
|---|---|
| `judas_swing` | Faux move directionnel suivi du vrai mouvement |
| `liquidity_grab_reversal` | Grab de liquidité + reversal structurel |
| `range_breakout` | Breakout de range après accumulation |

### Famille Momentum / Continuation

| Playbook | Description |
|---|---|
| `momentum_ignition` | Ignition de tendance avec displacement fort |
| `compression_breakout` | Breakout après compression de range |
| `synthetic_structure` | Construction structurelle synthétique |

### Famille Reversal

| Playbook | Description |
|---|---|
| `reversal_premium` | Reversal premium en zone de discount/premium |
| `failed_breakout` | Trade contre un breakout qui échoue |
| `accum_orderflow` | Accumulation détectée par order flow |

### Famille Forex-spécifique

| Playbook | Description |
|---|---|
| `orb_playbook` | Opening Range Breakout (London / NY open) |
| `opr_playbook` | Opening Price Reversal |
| `dxy_correlation_playbook` | Trade basé sur la corrélation DXY |

### Famille Unicorn / Spéciaux

| Playbook | Description |
|---|---|
| `unicorn_playbook` | Setup Unicorn ICT (Sweep + FVG + MSS aligné) |
| `rsd` | Reversal Structure Detector |

---

## Activation par contexte

Tous les playbooks ne sont pas appelés à chaque cycle. La sélection des candidats dépend de :

- **Asset class** : certains playbooks sont forex-only ou crypto-only.
- **Timeframe** : chaque playbook déclare ses TFs supportés (par exemple 5m/15m pour les scalps, 1h/4h pour les continuations).
- **Régime** : `compression_breakout` ne s'active qu'en régime range, `momentum_ignition` qu'en régime trend.
- **Phase** : `accumulation_*` exige `phase=ACCUMULATION` (Wyckoff), `judas_swing` exige `phase=MANIPULATION`.
- **Sentinels disponibles** : un playbook qui dépend de `displacement_sentinel` est skipped si ce sentinel n'a pas de signal.

---

## Différences asset-class

| Playbook | Crypto | Forex/Métaux |
|---|---|---|
| `sweep_*` | ❌ DÉSACTIVÉ | ✅ ACTIF |
| `orb_playbook`, `opr_playbook`, `dxy_correlation_playbook` | ❌ | ✅ |
| Tous les autres | ✅ | ✅ |

---

## Discoverabilité

Les playbooks sont chargés dynamiquement par le `playbook_router` à partir du dossier `playbooks/`. Chaque fichier doit définir :

```python
MODULE_NAME = "nom_du_playbook"

def execute(context: dict) -> dict:
    """Évalue le contexte et retourne un plan ou inactive."""
    ...

def _load_params() -> dict:
    """Charge les paramètres depuis module_tuning."""
    ...
```

Un playbook qui ne respecte pas ce contrat est ignoré au chargement.
