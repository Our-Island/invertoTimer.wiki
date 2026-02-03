# Showcases

Showcases are the “presentation layer” of invertoTimer. While a timer is counting down, showcases decide what players actually see: a quiet actionbar reminder that updates every second, a bossbar that fills the top of the screen, a periodic chat message, or a title sequence that punctuates the final moments. They’re designed to be expressive without forcing you into one format—each type fits a different style of announcement.

Showcases live under:

- `timers.<id>.showcases`

A timer can define one showcase, several, or none at all.

## How Scheduling Works

Every showcase has its own schedule relative to the timer’s target moment. Two fields control the lifecycle:

- `start-at` — how long before the target the showcase becomes active  
  Examples: `10m`, `30s`, `1h`, `1d`
- `interval` — how often it updates / re-sends  
  Examples: `1s`, `5s`, `30s`, `1m`

Once the remaining time is within the `start-at` window, the showcase begins running on its interval. If `start-at` is omitted, the showcase begins as soon as the timer has a valid next target.

## After Text

For formats that naturally “sit” on the screen—actionbar, bossbar, and title—there’s a second phase called `after`. Instead of ending exactly at the target moment, the showcase can continue displaying a celebratory or informational message for a fixed duration.

```yml
after:
  text: "Happy New Year!"
  duration: 10m
```

Conceptually, the `after` message becomes active right when the countdown reaches zero, and stays visible until the duration is over. This is a clean way to handle “event started” messaging without creating a separate timer.

## Actionbar Showcase

Actionbar is a subtle, lightweight display that sits above the hotbar. It’s ideal for continuous countdowns because it’s visible but not intrusive.

```yml
showcases:
  actionbar:
    start-at: 1h
    interval: 1s
    text: "<yellow>New Year in</yellow> <white>{remaining}</white>"
    after:
      text: "<gold>Happy New Year!</gold>"
      duration: 10m
```

## Bossbar Showcase

Bossbar is the most “event-like” display: it’s hard to miss and communicates urgency well. The bossbar showcase supports an optional `color`:

- `pink | blue | red | green | yellow | purple | white` (case-insensitive)  
  Invalid or missing values fall back to a safe default.

```yml
showcases:
  bossbar:
    start-at: 1h
    interval: 1s
    color: red
    text: "<gradient:red:yellow>New Year in {remaining}</gradient>"
    after:
      text: "<gold>Happy New Year!</gold>"
      duration: 10m
```

### Progress Behavior

Bossbar progress is tied to `start-at`. When the showcase activates, progress starts at `1.0`, then decreases toward `0.0` as time approaches the target. With `start-at: 1h`, that bar will steadily drain over one hour. This makes the bossbar useful even for players who aren’t reading text: the visual alone signals how close the event is.

## Text Showcase (Chat Messages)

The `text` showcase posts periodic messages to chat. It’s a better fit for lower-frequency reminders—especially when you want players to notice without placing a persistent UI element on screen.

```yml
showcases:
  text:
    start-at: 10m
    interval: 30s
    text: "<gray>[Timer]</gray> <white>{remaining}</white> left"
```

Because chat is permanent and scrollable, choose intervals carefully. A common pattern is 30 seconds or 1 minute in the final stage, and longer intervals earlier on.

## Title Showcase

Title is the “big moment” tool. It can display a title and subtitle with fade timings, making it perfect for dramatic countdown finishes, event starts, or short announcements.

In invertoTimer, `title` is a single showcase entry that holds both title and subtitle in one structure:

```yml
showcases:
  title:
    start-at: 10m
    interval: 5s
    text:
      - "<gold>New Year</gold>"      # title
      - "<gray>{remaining}</gray>"   # subtitle
      - "0"                          # fadeIn seconds (optional)
      - "2"                          # stay seconds   (optional)
      - "0"                          # fadeOut seconds(optional)
    after:
      text:
        - "<gold>Happy New Year!</gold>"
        - "<gray>🎉</gray>"
        - "0"
        - "2"
        - "0"
      duration: 30s
```

The `text` value can be either:

- a plain string: treated as the title, subtitle becomes empty
- a list/array: `[title, subtitle, fadeIn, stay, fadeOut]`
