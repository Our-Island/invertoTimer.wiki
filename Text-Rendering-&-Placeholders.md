# Text Rendering & Placeholders

invertoTimer treats most player-facing text as more than “just a string”. Before anything is shown to a player, the plugin runs it through a rendering process that can pull in translated messages, substitute countdown values, and interpret MiniMessage styling.

This is what makes configuration flexible: you can write short, readable texts in YAML, while the plugin turns them into dynamic, localized, styled output at runtime.

## Language Tokens: `{i18n:key}`

The first layer focuses on internationalization. Instead of hardcoding messages directly into configs, you can reference a key from the language bundle using `{i18n:key}`. This keeps your configuration clean and lets you swap languages without rewriting every timer.

A typical usage looks like this:

```yml
text: "{i18n:itimer.command.list.header}"
```

When rendered, the token is replaced with the matching entry from your `lang/<lang>.properties` file. If a key is missing, you’ll get the original key.

## invertoTimer Placeholders

After language tokens are resolved, invertoTimer injects runtime values using curly placeholders. These placeholders are designed around timers: they reference identifiers, descriptions, target timestamps, and the time remaining until an event triggers.

You can rely on the following core placeholders:

- `{id}` — the timer ID
- `{description}` — the timer description string
- `{target}` — the formatted target time
- `{total_seconds}` — remaining time as raw seconds
- `{remaining}` — a human-friendly remaining time string
- `{days}` `{hours}` `{minutes}` `{seconds}` — time units derived from the countdown
- `{animation:<id>}` — inserts a frame from an animation defined in `animations.yml`

[Animations](Animations) are treated like text generators: the placeholder is replaced with the current frame, and that frame text can itself contain other placeholders and MiniMessage tags. This makes it possible to build animated countdowns without duplicating logic in multiple places.

## MiniMessage

Once all token substitutions are done, the result is interpreted as MiniMessage. That’s how you get gradients, colors, and formatting without writing JSON components by hand.

Some commonly used tags:

- `<red>text</red>`
- `<gold>`, `<yellow>`, `<gray>`
- `<gradient:red:yellow>...</gradient>`

Because MiniMessage is applied after placeholder expansion, placeholders can safely appear inside styled text, and the final output will be rendered exactly as intended.

## MiniPlaceholders Support (Optional)

If [MiniPlaceholders](https://miniplaceholders.github.io/) is installed on the proxy, its tags can be used alongside MiniMessage. This enables richer, player-aware placeholders (for example, player name, server info, or other context-provided values), without invertoTimer needing to implement them itself.

Avaliable placeholders can be find at the [MiniPlaceholders' documentation](https://miniplaceholders.github.io/docs/user-guide/Placeholders).

## Practical Guidance

There is one important exception to keep in mind: commands are not player-visible components. In `command` actions, the `command` field is treated as a plain string and is executed as-is; MiniMessage formatting **does not** apply there. For essentially everything else that ends up on the player’s screen—bossbars, actionbars, titles, chat messages, and animation frames—you can write text as MiniMessage and freely mix in `{i18n:...}` and curly placeholders.
