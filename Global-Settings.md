# Global Settings (config.yml)

`config.yml` defines the global behavior of invertoTimer. These settings shape how timers are evaluated across your network, what language the plugin uses for its own messages, and which backend servers are allowed to receive timer-related output by default.

## Language (`lang`)

The `lang` option controls the language bundle used for plugin messages, including command feedback and built-in descriptions. It does not translate your custom timer texts automatically—those should use `{i18n:key}` tokens if you want them localized.

The value must match a properties file under:

`src/main/resources/lang/<lang>.properties`

Example:

```yml
lang: "en_us"
```

Practical advice: if you maintain multiple languages, keep keys stable and treat language files as “UI resources”, just like translations in other software projects. This makes updates predictable and avoids breaking existing configuration text that references `{i18n:...}`.

## Timezone (`timezone`)

Timers need a timezone to interpret cron schedules and fixed timestamps consistently. The `timezone` field sets the default ZoneId used throughout the plugin.

Example:

```yml
timezone: "Etc/UTC"
```

This value must be a valid Java `ZoneId` string such as:

- `Asia/Shanghai`
- `UTC`
- `Europe/Paris`

You can find the list of avaliable timezone IDs at here: [https://en.wikipedia.org/wiki/List_of_tz_database_time_zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

Choosing the right timezone is especially important for cron timers, because a cron expression like “midnight” only makes sense relative to a specific region. If your network spans multiple regions, it’s usually better to pick one canonical timezone (often UTC) and document it, rather than allowing ambiguity.

## Global Server Limitation (`limitation`)

Large Velocity networks often have backend servers that shouldn’t receive global announcements, like development servers, isolated minigames, staging environments, or staff-only hubs. The global limitation gives you a consistent baseline filter for all timers.

This limitation is checked using the player’s currently connected backend server name (the server name in your Velocity configuration). It is applied before any per-timer limitation, so it works as a network-level “gate”.

Configuration structure:

```yml
limitation:
  mode: blacklist
  list:
    - game1
    - test1
```

`mode` controls how the list is interpreted:

- `blacklist`: block players on listed servers, allow everyone else
- `whitelist`: allow players on listed servers, block everyone else

In practice:

- Use **blacklist** when most servers should receive timer output, but a few should be excluded.
- Use **whitelist** when only a small set of servers should receive timer output (for example, only hubs/lobbies).

Because per-timer limitations are evaluated after the global limitation, you can combine them to create clean rules such as “never affect test servers globally, and for this specific timer only target hub and lobby”.

## Example config.yml

```yml
lang: "en_us"
timezone: "Etc/UTC"
limitation:
  mode: blacklist
  list:
    - game1
    - test1
```