# Commandes utiles

> Voir aussi : [[Developer Guide]] · [[GEM Diagnostic Queries]] · [[Launcher LaunchDash]] · [[Useful Commands|Commandes utiles]]

---

## Opérations bot

```powershell
# Démarrer le bot
cd R:\Crypto\Script\bot-trading
.\start-bot.ps1

# Démarrer les dashboards
.\LaunchDash.ps1

# Arrêter les dashboards
.\LaunchDash.ps1 -Stop
```

---

## Surveillance

```powershell
# Documentation Swagger de l'API
http://localhost:5051/docs

# Dashboard ngrok
http://localhost:4040
```

---

## Diagnostics base de données

### Décisions récentes

```sql
SELECT id, symbol, timeframe, direction, reason_code,
       confidence_after_cost, rr_after_cost, take_trade
FROM bot_trading.decisions
WHERE timestamp > NOW() - INTERVAL '1 hour'
ORDER BY id DESC
LIMIT 20;
```

### Santé des sentinels

```sql
SELECT sentinel, status, count(*),
       round(avg(score)::numeric, 3) AS avg_score
FROM bot_trading.sentinels_tracking
WHERE created_at > NOW() - INTERVAL '2 hours'
GROUP BY sentinel, status
ORDER BY avg_score DESC;
```

### Trace du pipeline d'exécution

```sql
SELECT d.symbol, d.take_trade, d.bridge_eligible, d.reason_code,
       t.id AS trade_id, t.status, t.pnl_usd
FROM bot_trading.decisions d
LEFT JOIN bot_trading.trades t ON t.decision_id = d.id
WHERE d.timestamp > NOW() - INTERVAL '24 hours'
  AND d.take_trade = TRUE
ORDER BY d.id DESC;
```

> Plus de requêtes : [[GEM Diagnostic Queries]].

---

## Audit Meta-GEM (Gemini)

```bash
# Audit d'un fichier unique
python tools/gemini_repo_client.py audit <path>

# Audit multi-fichiers
python tools/gemini_repo_client.py audit-batch <path1> <path2>

# Audit complet
python tools/gemini_repo_client.py audit-full

# Revue d'architecture
python tools/gemini_repo_client.py architecture
```

> Détails : [[Gemini Bridge MetaGEM]].

---

## Validation de fichiers

```python
# TOUJOURS après modification d'un fichier Python
import py_compile
py_compile.compile(r'file.py', doraise=True)
print('OK')
```

> Voir [[Coding Conventions]] §7 pour le pattern complet.

---

## Surveillance Wong Brain

```sql
-- Dernier état psychologique
SELECT psy_state, intensity, snapshot_at
FROM bot_trading.psy_snapshots
ORDER BY snapshot_at DESC LIMIT 1;

-- Drift de latence récent
SELECT drift_label, drift_ratio, snapshot_at
FROM bot_trading.latency_snapshots
ORDER BY snapshot_at DESC LIMIT 5;

-- Mémoire système
SELECT key, value, updated_by, updated_at
FROM bot_trading.system_state
WHERE namespace = 'wong_brain'
ORDER BY updated_at DESC;
```

> Détails : [[Wong Brain Analytics]].

---

## Service Ollama Sentinel

```powershell
# Démarrer
nssm start OllamaSentinel

# Redémarrer (après modification de checks.yaml)
nssm restart OllamaSentinel

# Arrêter
nssm stop OllamaSentinel

# Logs
Get-Content R:\Crypto\Script\logs\ollama_sentinel.log -Tail 50 -Wait
```

> Détails : [[Ollama Sentinel]].
