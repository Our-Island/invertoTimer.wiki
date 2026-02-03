# invertoTimer Wiki

This is the invertoTimer Wiki, you can find anything that you need about the plugin!

invertoTimer is a lightweight Velocity plugin for global countdowns and scheduled server-wide events.  
It’s designed for “whole network” moments such as New Year, grand openings, maintenance reminders, and other timed announcements — with configurable timers, multiple display modes, flexible actions, and text animations.

## Features

- Timers based on **cron** (repeat) or **fixed time** (one-shot)
- **Showcases** to display countdowns (actionbar / bossbar / chat / title)
- **Actions** to trigger operations at offsets (send text, transfer players, run commands)
- Server limitations (**global + per-timer**) to include/exclude specific backend servers
- i18n language files and **MiniMessage** formatting for player-visible text
- `{i18n:key}` tokens for translating player-visible texts
- `{animation:<id>}` placeholder to render animated text defined in `animations.yml`

## Configuration Files

The plugin uses three config files:

- `config.yml`: global settings (language, timezone, global limitation, etc.)
- `timer.yml`: timer definitions (timers, showcases, actions)
- `animations.yml`: animation definitions used by `{animation:<id>}`

## Quick Links

- [Installation & Quick Start](Quick-Start.md)
- [Timers](Timers.md)
- [Text Rendering & Placeholders](Text-Rendering.md)
- [Animations](Animations.md)
- [Showcases](Showcases.md)
- [Actions](Actions.md)
- [Config Templates](Config-Templates.md)
