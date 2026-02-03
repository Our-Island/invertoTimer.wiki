# Installation & Quick Start

## Install

Installation of the plugin is easy!

- Download the .jar file from Hangar, Modrinth, or GitHub ~~(Workflows could also work but why?)~~
- Put it into your Velocity `plugins/` folder
- Start the proxy once to generate configuration files

## Configure

Now it's time to configure the plugin as you want.

- Edit the `config.yml` file for basic options like language, timezone, and global limitation
- Edit the `timer.yml` file to add your custom timer

## Minimal Example

Here are some minimal example that can help you to quickly understand.

### animations.yml

```yml
animations:
  new-year-bossbar:
    interval: 0.5
    text:
      - "<gold>Happy New Year!</gold>"
      - "<yellow>New Year in</yellow> <white>{remaining}</white>"
```

### timer.yml

```yml
timers:
  new-year:
    description: "New year timer."
    cron: "0 0 1 1 *"
    showcases:
      bossbar:
        start-at: 1h
        interval: 1s
        color: red
        text: "{animation:new-year-bossbar}"
    actions:
      - type: text
        shift: 0s
        options:
          text-type: title
          info:
            - "<gold>Happy New Year!</gold>"
            - "<gray>🎉</gray>"
            - "0"
            - "2"
            - "0"
```

## Reload

The plugin support hot-reload, so you can modify configs and reload in game to see the changes immediately!

```txt
/itimer reload
```