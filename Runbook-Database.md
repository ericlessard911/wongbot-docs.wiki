# Runbook — Database

Connection: PostgreSQL `bot_trading` schema. Access via `wongbot_stdio:query_db` MCP tool.

## Quick checks

### Is bot writing?

> **Requête de runbook retirée du wiki public.** Le runbook DBA complet (incluant requêtes, seuils d'alerte, procédures de récupération) est dans le wiki interne.

If any > 5 min ago and bot supposed to be running → investigate.

### Open trades right now

> **Requête de runbook retirée du wiki public.** Le runbook DBA complet (incluant requêtes, seuils d'alerte, procédures de récupération) est dans le wiki interne.

### PnL last N days by broker

> **Requête de runbook retirée du wiki public.** Le runbook DBA complet (incluant requêtes, seuils d'alerte, procédures de récupération) est dans le wiki interne.

### Inter-AI messages addressed to me

> **Requête de runbook retirée du wiki public.** Le runbook DBA complet (incluant requêtes, seuils d'alerte, procédures de récupération) est dans le wiki interne.

## Schema introspection

Always run **before** querying an unknown table:

> **Requête de runbook retirée du wiki public.** Le runbook DBA complet (incluant requêtes, seuils d'alerte, procédures de récupération) est dans le wiki interne.

List all tables in schema:

> **Requête de runbook retirée du wiki public.** Le runbook DBA complet (incluant requêtes, seuils d'alerte, procédures de récupération) est dans le wiki interne.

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
