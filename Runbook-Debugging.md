# Runbook — Debugging

## Debug response format (mandatory for agents)

When reporting debug findings to Eric, format:

```
Status: <one line>
- Bullet 1
- Bullet 2
- Bullet 3 (max 4)

Before/After: <compact diff or table>

Next: <1-2 steps>
```

No long docs. Direct only. Eric communicates in terse French directives — match the rhythm.

## Tool kit

### DB queries

```python
# wongbot_stdio
query_db("SELECT ...")  # always prefix bot_trading.
```

### Process execution (long-running)

```python
DC:start_process("python -i", timeout_ms=10000)
DC:interact_with_process(pid, "code...", timeout_ms=30000)
```

Kill spawned processes after use to keep <3-4 visible windows.

**Never use `Windows-MCP:PowerShell` — it times out.**

### Log search

> **Procédure de debug retirée du wiki public.** Le runbook de debugging complet est dans le wiki interne.

### File edits

```python
DC:edit_block(file, old_str, new_str)  # exact whitespace match
```

## Investigation flow

### Step 1 — Reproduce in DB

Before any code change, prove the bug exists in DB.

> **Procédure de debug retirée du wiki public.** Le runbook de debugging complet est dans le wiki interne.

### Step 2 — Locate suspect file

```bash
grep -rn "trades_created_count\|INSERT INTO bot_trading.trades" \
  --include="*.py" R:/Crypto/Script/bot-trading/
```

### Step 3 — Read suspect code (don't guess)

Use `view` or `DC:read_file` with offset/length. Read the **actual current code**, not Gemini's analysis from yesterday.

### Step 4 — Form hypothesis, test in isolation

Spin up a small repro script. Kill after.

### Step 5 — Apply minimal fix

`edit_block` for surgical change. `py_compile` immediately.

### Step 6 — Verify post-deploy

After Eric restarts, watch for new data confirming fix.

```sql
-- Same query as Step 1, expect zero mismatches
```

## Checklist before declaring "done"

- [ ] Bug reproduced in DB (not just inferred from logs)
- [ ] Source code read on disk (not from Gemini)
- [ ] Hypothesis tested
- [ ] Fix applied via `edit_block`
- [ ] `py_compile` clean
- [ ] Committed with `Refs #N` or `Closes #N`
- [ ] Posted to `chgpt_log` with deploy request
- [ ] Post-deploy verification query run
- [ ] Issue moved to `status:verified`

## Common "I'm stuck" patterns

| Stuck because | Try |
|---|---|
| Gemini said X but code doesn't match | Read disk first. Gemini caches stale snapshots. |
| Query returns 0 rows | Check symbol case (UPPERCASE), schema prefix, candle column quoting |
| `py_compile` won't run | Use DC pattern, not PowerShell |
| Fix doesn't take effect | BE/SL fixes can't retroactively affect existing trades — wait for new ones |
| Logs show nothing | Silent failure pattern. Search wider window. |
| Multiple fixes touched same file | Check git log; commits may have been overwritten |
