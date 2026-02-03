# Timers

Timers are the core of invertoTimer. Each timer defines **when** an event happens (cron or fixed time), **who** it applies to (limitations), and **what** the plugin does during the countdown (showcases) and at specific moments (actions).

Timers are configured under `timers:` in `timer.yml`.

## What is a Timer?

A timer is a named configuration section (its YAML key is the timer `id`). A timer consists of:

- `id`: A unique ID to identify the timer
- `description`: A human-readable description explaining the purpose of the timer
- Time specification: `cron` **or** `time`
- `limitation`: Optional per-timer server limitation (applies after the global limitation)
- `showcases`: Periodic timer information displays (bossbar/actionbar/chat/title)
- `actions`: One-shot triggers executed at offsets (before/at/after the target)

Minimal structure:

```yml
timers:
  <id>:
    description: "..."
    cron: "..."   # OR time: "..."
    limitation: { ... }     # optional
    showcases: { ... }      # optional
    actions: [ ... ]        # optional
```

## Time Specification

Choose **ONE**:

- `cron`: 5-field cron format: `min hour day month week`
- `time`: one-shot absolute time: `yyyy-MM-dd HH:mm:ss`

Example:

```yml
timers:
  new-year:
    description: "New year timer."
    cron: "0 0 1 1 *"
    # time: "2026-01-01 00:00:00"
```

### cron (repeat)

Use cron if the timer should repeat (e.g. every year/month/week).  
Cron is evaluated in the timezone configured in `config.yml`.

Notes:

- Format: `minute hour day-of-month month day-of-week`
- Day-of-week supports `0`/`7` as Sunday, and `MON..SUN` names if enabled in your build.
- Day-of-month + day-of-week follows traditional cron semantics (OR when both are restricted).

Common examples:

```yml
# Every day at 00:00
cron: "0 0 * * *"

# Every hour at minute 0
cron: "0 * * * *"

# Every week on Sunday at 00:00 (Sunday = 0)
cron: "0 0 * * 0"

# Every year on Jan 1st at 00:00
cron: "0 0 1 1 *"
```

### time (one-shot)

Use `time` for a single scheduled event.

```yml
time: "2026-01-01 00:00:00"
```

Rules:

- If `time` is in the past, the timer will not run again.
- The time string is interpreted in the timezone configured in `config.yml` unless your implementation overrides this.

---

## Limitations (Global + Per-timer)

Limitation controls **which backend servers’ players** will see showcases and be affected by actions.

Limitation is evaluated by the player’s **current connected backend server name** (Velocity server name).

- Global limitation is in `config.yml`
- Per-timer limitation is in `timer.yml` under each timer

### Modes

- `blacklist`: deny listed servers, allow others
- `whitelist`: allow listed servers, deny others

Example:

```yml
# config.yml
limitation:
  mode: blacklist
  list:
    - test1
    - game1
```

Per-timer limitation overrides globally by applying **after** the global rule:

```yml
timers:
  new-year:
    limitation:
      mode: whitelist
      list:
        - hub
        - lobby
```

### How global + per-timer combine

The practical rule:

1) If the player is blocked by the global limitation → they are blocked.
2) Otherwise, if the timer has its own limitation → apply it.
3) Only players who pass both checks are “allowed” for that timer.

This lets you do things like:

- Global blacklist for dev/test servers
- Timer whitelist for “only hubs/lobbies”

## Tips

- Prefer `cron` for repeating events (New Year, weekly maintenance reminders).
- Use `time` for special one-time moments (grand opening, scheduled shutdown).
- Always verify timezone in `config.yml` before testing cron/time triggers.
- Keep `id` stable: it is used by commands, placeholders (`{id}`), and logs.
