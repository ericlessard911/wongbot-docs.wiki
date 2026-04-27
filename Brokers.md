# Brokers — Configuration et routage

> Voir aussi : [[Broker Connectors]] · [[Risk Management ULTRA SAFE]] · [[Environment Variables]]

---

## Comptes actifs

BrokerCompteTypeAsset class**Bitget**sole protected accountLIVE (capital réel)Crypto Perpetuals**FTMO MT5**challenge / fundedDEMO (challenge ou funded selon phase)Forex / Métaux**HERO-FX MT5**secondaryDEMOForex / Métaux**HERO-FX TradeLocker**secondaryDEMOForex / Métaux**Kraken**flexDEMO (étiqueté LIVE par erreur dans la DB, basse priorité)Crypto

> **Bitget est l'unique compte real-money** ; tous les autres sont des comptes demo. La gestion du risque s'applique néanmoins à tous (capital virtuel des comptes demo doit refléter une discipline réelle).

---

## Routage par asset class

Asset classRoutage par défautCrypto PerpetualsBitgetForex MajorsFTMO-MT5 + HERO-FX-MT5 + HERO-FX-TradeLocker (multi-broker)Forex CrossesidemMétauxidem

> Le routage multi-broker permet de répartir l'exposition et de comparer la performance d'un même setup à travers plusieurs brokers (audit comparatif).

## Politique de routage

- `routing/*.py` définit la politique de sélection du broker pour un symbol donné.
- Chaque décision peut produire jusqu'à 3 trades (un par broker forex).
- Les trades sont taggués avec `broker_id` + `execution_mode` (`real` / `paper` / `virtual`).

---

## Informations stockées en DB

TableColonneContenu`decisionsselected_brokers` (ARRAY)Liste des brokers cibles pour cette décision`decisionsbroker_allocation` (JSONB)Répartition des volumes par broker`tradesbroker_id`Broker qui a exécuté ce trade`tradesexecution_modereal` / `paper` / `virtualtradesmetadata` (JSONB)Détails de l'ordre côté broker (ID, timestamp d'exécution, prix de remplissage)

---

## Limites par broker

Chaque connecteur applique ses propres limites :

- **Position size** : limite broker (par exemple Bitget : leverage max 75× pour BTCUSDT, mais cappé à 3× par WongBot).
- **Order count** : Bitget limite à environ 50 ordres pending par symbol.
- **Rate limit** : tous les brokers ont des rate limits API ; chaque connecteur les respecte avec backoff.
- **Margin** : si la marge requise excède la marge disponible, rejet `INSUFFICIENT_MARGIN`.

---

## Garde-fous

- **Pas de credentials dans le code** — les API keys et secrets sont dans `.env` (non versionné).
- **Pas d'auto-creation de compte** — l'opérateur crée les comptes manuellement.
- **Pas d'auto-deposit/withdrawal** — le bot n'a pas accès aux fonctions de retrait.
- **Heartbeat broker** — chaque connecteur écrit dans `system_state` un heartbeat (`heartbeat:broker_<name>`). Si stale &gt; 5 min → alerte Ollama Sentinel.
- **Validation pré-trade** — avant chaque ordre, le connecteur vérifie que le compte est actif, que le marché est ouvert et que le spread est dans les bornes.
