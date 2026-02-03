# Actions

Actions are the “execution layer” of invertoTimer. While [showcases](Showcases) are responsible for what players see during a countdown, actions define what happens at specific moments—sending announcements, moving players, or triggering commands. Each action fires once per target occurrence, making them ideal for milestones such as “10 minutes left”, “event starts now”, or “cleanup 30 seconds after”.

Actions are configured under `timers.<id>.actions` in `timer.yml`. Every entry represents a single trigger with a time offset relative to the timer’s target time.

## How the Timing Works

The key that controls timing is `shift`. It represents a duration offset from the target moment:

- Negative values happen before the target (e.g. `-30m`)
- `0s` happens exactly at the target
- Positive values happen after the target (e.g. `5s`)

This design keeps configuration intuitive: you don’t need to compute an absolute timestamp for each trigger—only how far it should be from the moment the timer reaches zero.

Each action also has a `type`, which determines what operation will be performed. invertoTimer supports three action types: `text`, `transfer`, and `command`.

## Text Actions

Text actions deliver messages to players. They are the most flexible action type because they use the same rendering rules as showcases: i18n tokens, [placeholders](Text-Rendering-&-Placeholders), [animations](Animations), and MiniMessage formatting can all be used to construct dynamic messages.

A simple chat message looks like this:

```yml
- type: text
  shift: -30m
  options:
    text-type: message
    info: "<green>Ready?</green>"
```

### Titles and Subtitles

Title-related text has more structure than a plain message. For `text-type: title` or `text-type: subtitle`, the `info` field can be written in two styles.

If `info` is a string, it is treated as “single-line” content. With `text-type: title`, that string becomes the title; with `text-type: subtitle`, that string becomes the subtitle. This is convenient for short, simple use cases.

For more control, use a list form, which allows you to define both title and subtitle, plus fade timings:

```yml
- type: text
  shift: 0s
  options:
    text-type: title
    info:
      - "<gold>Happy New Year!</gold>"
      - "<gray>{remaining}</gray>"
      - "0"
      - "2"
      - "0"
```

The list format is interpreted as:

- index `0`: title text  
- index `1`: subtitle text  
- index `2`: fade-in seconds (optional)  
- index `3`: stay seconds (optional)  
- index `4`: fade-out seconds (optional)  

This format pairs well with placeholders. For example, you can display `{remaining}` in the subtitle during the final moments, or swap in `{animation:<id>}` for a more celebratory effect.

## Transfer Actions

Transfer actions move players to another backend server. This is particularly useful when you want to funnel everyone into a lobby before an event, move participants to an arena, or return players to hub after an activity ends.

```yml
- type: transfer
  shift: -15m
  options:
    target: hub
    transferee: ".*"
```

The `target` field is the destination server name as defined in Velocity’s server configuration. The `transferee` field is a Java regular expression tested against the player’s username using `matches()` (full match). That means your pattern should describe the entire name unless you explicitly include `.*`.

When you need broad coverage, these patterns are typical:

- All online players: `".*"`
- Names starting with `Steve_`: `"^Steve_.*$"`
- Only Alice or Bob: `"^(Alice|Bob)$"`

Transfer actions respect the timer’s limitation rules, so players on excluded servers won’t be affected.

## Command Actions

Command actions execute configured commands either as the proxy console or as players. They’re useful for integrating with other plugins, triggering scripts, or running administrative tasks at an exact countdown offset.

```yml
- type: command
  shift: 5s
  options:
    executor: player
    match: ".*"
    command: "/function t"
```

The execution mode is controlled by `options.executor`.

- With `executor: console`, the command is run by the proxy console. In this mode, any player matching rules are ignored.
- With `executor: player`, the command is executed through the matched players’ backend connection. Matching uses `options.match`, which is also a Java regex checked with `matches()`.

Because commands are not rendered as player-facing components, `command` is treated as a plain string. MiniMessage formatting does not apply here. If you need dynamic command strings, prefer using placeholders only if your implementation explicitly supports string rendering for commands, and keep the content simple and predictable.
