# Requêtes de diagnostic GEM

> Voir aussi : [[Database Schema]] · [[Database Tables Reference]] · [[Gemini Bridge MetaGEM]]

> Cette page rassemble les requêtes SQL utiles pour le diagnostic du système.\
> Toutes les tables sont préfixées `bot_trading.` selon les conventions de [[Coding Conventions]].

---

## Rejets récents par raison

```sql
SELECT symbol, timeframe, reason_code, count(*)
FROM bot_trading.decisions
WHERE timestamp > NOW() - INTERVAL '1 hour'
  AND take_trade = FALSE
GROUP BY symbol, timeframe, reason_code
ORDER BY count DESC;
```

## Santé des sentinels (dernière heure)

```sql
SELECT sentinel, count(*), avg(confidence), avg(score)
FROM bot_trading.sentinels_tracking
WHERE created_at > NOW() - INTERVAL '1 hour'
GROUP BY sentinel
ORDER BY count DESC;
```

## Décisions notées (24h)

```sql
SELECT id, symbol, timeframe, direction,
       confidence_after_cost, rr_after_cost,
       trade_grade, reason_code
FROM bot_trading.decisions
WHERE confidence_after_cost IS NOT NULL
  AND timestamp > NOW() - INTERVAL '24 hours'
ORDER BY id DESC
LIMIT 20;
```

## Trace d'exécution du pipeline

```sql
SELECT d.id, d.symbol, d.take_trade, d.bridge_eligible,
       d.trades_created_count,
       t.id AS trade_id, t.status
FROM bot_trading.decisions d
LEFT JOIN bot_trading.trades t ON t.decision_id = d.id
WHERE d.timestamp > NOW() - INTERVAL '1 hour'
ORDER BY d.id DESC
LIMIT 20;
```

## Distribution directionnelle (détection de biais LONG/SHORT)

```sql
SELECT direction, count(*),
       avg(rr_before_cost) AS avg_rr,
       avg(confidence_after_cost) AS avg_conf
FROM bot_trading.decisions
WHERE take_trade = TRUE
  AND timestamp > NOW() - INTERVAL '30 days'
GROUP BY direction;
```

## Performance par playbook (30 jours)

```sql
SELECT playbook_signature,
       count(*) AS trades,
       round(100.0 * sum(CASE WHEN result_text = 'win' THEN 1 ELSE 0 END) / NULLIF(count(*), 0), 1) AS wr_pct,
       round(sum(pnl_usd)::numeric, 2) AS total_pnl,
       round(avg(pnl_usd)::numeric, 2) AS avg_pnl
FROM bot_trading.trades
WHERE created_at > NOW() - INTERVAL '30 days'
GROUP BY playbook_signature
ORDER BY total_pnl DESC;
```

## État cognitif récent

```sql
SELECT psy_state, intensity,
       decisions_total, decisions_take_trade, decisions_blocked,
       sl_streak, tp_streak,
       avg_confidence, avg_reward, avg_stress, trust_score,
       snapshot_at
FROM bot_trading.psy_snapshots
ORDER BY snapshot_at DESC
LIMIT 10;
```

## Drift de latence du cycle

```sql
SELECT snapshot_at, drift_label, drift_ratio,
       p50_router_ms, p95_router_ms, p99_router_ms
FROM bot_trading.latency_snapshots
ORDER BY snapshot_at DESC
LIMIT 20;
```

## Mémoire système clé-valeur

```sql
SELECT namespace, key, value, updated_at, updated_by
FROM bot_trading.system_state
WHERE namespace = 'wong_brain'
ORDER BY updated_at DESC;
```

## Hypothèses actives

```sql
SELECT id, title, status,
       evidence_for, evidence_against,
       last_test_result, last_tested_at
FROM bot_trading.hypotheses
WHERE status IN ('pending', 'validated')
ORDER BY last_tested_at DESC NULLS LAST;
```

## Backlog inter-IA (chgpt_log)

```sql
SELECT role, module, status,
       substring(message, 1, 120) AS preview,
       timestamp
FROM bot_trading.chgpt_log
WHERE status = 'unread'
ORDER BY id DESC
LIMIT 30;
```

## Findings d'audit ouverts

```sql
SELECT gem_id, module, title,
       status, action_status, action_assigned_to,
       detected_by, fixed_by
FROM bot_trading.gem_findings
WHERE status IN ('OPEN', 'FIXED')
ORDER BY priority NULLS LAST, id DESC;
```

---

## Conseils d'utilisation

- `raw_decision` est `text` — utiliser `::jsonb` pour les opérations JSON :

  ```sql
  SELECT raw_decision::jsonb -> 'rr_ratio' FROM bot_trading.decisions WHERE id = 12345;
  ```
- Les colonnes des chandeliers (`candles`) sont entre guillemets et capitalisées : `"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"`.
- Toujours préciser un `INTERVAL` pour borner les requêtes lourdes (sentinels_tracking, audit_pattern_tracking).
- Préférer `NULLIF(count(*), 0)` au lieu de `count(*)` dans les divisions pour éviter `division by zero`.
