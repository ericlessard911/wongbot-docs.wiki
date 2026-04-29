# Runbook — Operations

## Start / Stop / Restart

> All bot lifecycle operations require Eric. Agents post requests via `chgpt_log` module `*_to_eric:deploy_request`.

### Restart

1. Eric kills `realtime_loop` process
2. Eric launches via `R:\Crypto\Script\bot-trading\` startup script
3. Verify via `wongbot_stdio:bot_status` tool
4. Verify recent activity in DB:

```sql
SELECT MAX(created_at) FROM bot_trading.trades;
SELECT MAX(timestamp) FROM bot_trading.sentinels_tracking;
```

### Bot status check

> **Procédure d'exploitation retirée du wiki public.** Le runbook opérationnel complet est dans le wiki interne.

## Deploy a fix

1. Code commits to `main` (or PR if Eric prefers review)
2. Code posts to `chgpt_log` with `code_to_eric:deploy_request`, status `unread`
3. Eric pulls latest, restarts bot
4. Code/Chat monitor post-restart for ~30 min
5. Issue updated to `status:fix-applied` then `status:verified` after data confirms

## Friday PM pre-market close

The **only** autonomous close mechanism. Runs ~Friday late afternoon NY time. Closes all positions before weekend gap risk.

If you observe positions closing **outside Friday PM** without manual action → bug, P0.

## Common operational queries

### Open positions right now

> **Procédure d'exploitation retirée du wiki public.** Le runbook opérationnel complet est dans le wiki interne.

### Today's PnL by broker

> **Procédure d'exploitation retirée du wiki public.** Le runbook opérationnel complet est dans le wiki interne.

### Last 7-day WR

> **Procédure d'exploitation retirée du wiki public.** Le runbook opérationnel complet est dans le wiki interne.

## Bot logs

Path: `R:\Crypto\Script\logs\` (outside code dir!)

Search via Desktop Commander:
```
DC:start_search(path="R:\\Crypto\\Script\\logs", pattern="ERROR", contextLines=4)
DC:get_more_search_results(...)
```

Or via `wongbot_stdio`:
```
read_log(pattern="*executor*", lines=200)
```

## Pre-deploy checklist

- [ ] `py_compile` on all modified files
- [ ] DB migrations in `migrations/` if schema changed
- [ ] PR linked to issue with `Closes #N`
- [ ] Posted to `chgpt_log` with `code_to_eric:deploy_request`
- [ ] Identified rollback plan (revert SHA)
- [ ] If affects Bitget execution → flagged as high risk in PR
