# Connecteurs broker

> **Dossier** : `connectors/`\
> Voir aussi : [[Brokers]] · [[Architecture Layers]] · [[Risk Management ULTRA SAFE]]

---

## Inventaire des connecteurs

ConnecteurMarchéStatut`bitget_connector.py`Crypto Perpetuals (REST + WebSocket)**Production**`tradelocker_connector.py`Forex / Métaux HERO-FX (REST)**Production**`tradelocker_singleton.py`Singleton de session TradeLockerActif`mt5_connector.py`MetaTrader 5 via lib Python (FTMO)Actif`mt5_proxy_connector.py`Proxy d'isolation de processus MT5Actif`mt5_worker_process.py`Worker MT5 dédié (évite GIL)Actif`kraken_connector.py`Kraken (secondaire / demo — flex)Actif (demo)`coinbase_connector.py`CoinbaseNon actif en production`broker_factory.py`Factory de sélection de connecteurActif`trade_recorder.py`Enregistrement DB des tradesActif

---

## Asset class detection

**Source** : `utils/asset_class.py`

```python
is_crypto(symbol)   # → "crypto"
is_forex(symbol)    # → "forex"
get_asset_class()   # → "crypto" | "forex" | "metals" | "indices"
```

Utilisé par `cost_drag.py`, `trade_shadow.py`, `sweep_sentinel.py`, et la majorité des playbooks.

---

## Différentiation crypto vs forex/métaux

FeatureCRYPTOFOREX / MÉTAUX**Modèle cost drag**0.10 % du prix d'entrée (frais maker Bitget)Modèle pips (spread + commission)**Trigger SL drift**1.0 %0.3 %**SL min residual**0.3 %0.1 %**sweep_sentinel**DÉSACTIVÉ (`is_crypto()` → skip)ACTIF**Playbooks ORB / OPR / DXY**DÉSACTIVÉSACTIFS

---

## Garde-fous au niveau exécution

- **Pas de modification runtime** — le connecteur exécute l'ordre tel quel ; pas de recalcul de SL, TP ou direction (cf. [[Invariants 10 Execution]] §6).
- **Fail-closed sur rejet broker** — si le broker rejette un ordre, le rejet est journalisé et la décision est marquée `bridge_processed=FALSE` avec un `reason_code_broker`.
- **Surveillance par TradeShadow** — toute position ouverte est suivie en temps réel ; les positions orphelines (présentes côté broker mais absentes en DB, ou inversement) déclenchent une alerte (cf. [[Invariants 10 Execution]] §5).
