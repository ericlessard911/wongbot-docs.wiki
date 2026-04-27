# Runbook — Database

Connection: PostgreSQL `bot_trading` schema. Access via `wongbot_stdio:query_db` MCP tool.

## Quick checks

### Is bot writing?

```sql
SELECT MAX(timestamp) FROM bot_trading.sentinels_tracking;
SELECT MAX(created_at) FROM bot_trading.trades;
SELECT MAX(created_at) FROM bot_trading.decisions;
```

If any > 5 min ago and bot supposed to be running → investigate.

### Open trades right now

```sql
SELECT trade_id, symbol, broker_id, playbook, entry_price,
       stop_loss, take_profit, breakeven_activated, mfe, mae
FROM bot_trading.trades
WHERE status = 'open'
ORDER BY created_at DESC;
```

### PnL last N days by broker

```sql
SELECT
  broker_id,
  COUNT(*) AS trades,
  COUNT(*) FILTER (WHERE outcome = 'TP') AS tp,
  COUNT(*) FILTER (WHERE outcome = 'SL') AS sl,
  ROUND(SUM(pnl_usd)::numeric, 2) AS pnl
FROM bot_trading.trades
WHERE closed_at > NOW() - INTERVAL '7 days'
GROUP BY broker_id
ORDER BY broker_id;
```

### Inter-AI messages addressed to me

```sql
-- replace $ROLE with chat / code / gemini / copilot / eric
SELECT id, role, module, timestamp,
       substring(message, 1, 200) AS preview
FROM bot_trading.chgpt_log
WHERE status = 'unread'
  AND module LIKE '%\_to\_$ROLE:%' ESCAPE '\'
ORDER BY id DESC;
```

## Schema introspection

Always run **before** querying an unknown table:

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'bot_trading' AND table_name = '$TABLE'
ORDER BY ordinal_position;
```

List all tables in schema:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'bot_trading'
ORDER BY table_name;
```

## Anti-patterns to avoid

| Anti-pattern | Fix |
|---|---|
| `FROM trades` (no schema) | `FROM bot_trading.trades` |
| `WHERE symbol = 'btcusdt'` | `WHERE symbol = 'BTCUSDT'` |
| `SELECT open FROM ...candles...` | `SELECT "Open" FROM ...candles...` |
| `raw_decision -> 'field'` | `raw_decision::jsonb -> 'field'` |
| Joining without `bot_trading.` on both sides | Always prefix both |

## Migrations

Live in `migrations/` folder, dated:
- `migrations/2026-04-18_chgpt_log_role_v2.sql` — role check constraint update
- (more as needed)

Eric runs these manually. Do not auto-apply.

## Backup tables (currently empty, broken)

These are intended for multi-broker accounting but currently unused due to known bugs:

- `bot_trading.trades_orders`
- `bot_trading.trade_order_mapping`
- `bot_trading.multi_broker_trades`
- `bot_trading.trade_executions_audit`

Tracked under [P0-B issue](https://github.com/ericlessard911/bot-trading/issues?q=label%3AP0-critical).

## Performance notes

- `chgpt_log` grows fast — consider periodic archival of `status='done'` rows older than 30 days
- Candle tables per-symbol/per-TF — no index issues currently observed
- Always use `LIMIT` on exploratory queries
