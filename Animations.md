# Animations

Animations are a lightweight way to make timer text feel alive. Instead of showing the same message every tick, you can cycle through a set of frames—anything from a simple two-line blink effect to a longer sequence that conveys motion, urgency, or celebration. They work especially well in bossbars and actionbars, where short, changing text can draw attention without spamming chat.

Using an animation is as simple as placing a placeholder in any player-facing text:

```yml
{animation:<id>}
```

At render time, invertoTimer selects the current frame based on real time, swaps it into your message, and then continues rendering it as normal text. That means frame strings can include translations (`{i18n:...}`), countdown values like `{remaining}`, and full MiniMessage styling such as gradients and colors. The animation is just the source of the text; everything that happens after that behaves exactly like any other formatted message.

## How `animations.yml` is Structured

Animations live in `animations.yml` under a single root map:

- `animations:` — a map from animation id → animation definition

The animation id is the name you reference inside `{animation:<id>}` and should be unique.

## Two Ways to Define an Animation

Different animations call for different timing control. Some are best with a consistent rhythm, while others look better when a “key frame” lingers longer than the rest. For that reason, invertoTimer supports two definition styles.

### A) Simple fixed-interval frames

This is the most convenient format. Every frame lasts the same amount of time, and the plugin cycles through the list forever.

```yml
animations:
  new-year-bossbar:
    interval: 0.5
    text:
      - "Happy New Year!"
      - "New Year in {remaining}"
```

### B) Per-frame duration

Sometimes equal timing feels unnatural. Maybe you want a punchline to stay visible longer, or you want the first frame to “flash” quickly. In that case, define each frame explicitly with its own duration.

```yml
animations:
  new-year-bossbar2:
    frames:
      - duration: 0.5
        text: "Happy New Year!"
      - duration: 1
        text: "Happy!"
```

## Writing Better Frames

Good animation frames are short, readable, and purposeful. Bossbars and actionbars don’t have much space, so aim for messages that can be understood at a glance. MiniMessage formatting can do a lot of the visual work for you:

- Use `<gradient:...>` to create movement-like shimmer without changing content
- Use a few frames to alternate colors for urgency
- Combine icons (like `⏳` or `🎉`) with countdown placeholders sparingly

Because frames are rendered like normal text, you can do things like:

- Add translated segments: `{i18n:...}`
- Insert countdown data: `{remaining}`, `{days}`, `{hours}`, etc.
- Build a “status ticker” that feels dynamic without extra logic

## Using Animations in Timers

Once an animation is defined, referencing it is just a placeholder substitution. Here’s a common use case: a bossbar that swaps between a celebratory line and the countdown.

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
```

The bossbar still updates on its own `interval` (here: every second), while the animation frame selection uses the animation timing. This separation makes configuration flexible: the display update rate and the animation rhythm don’t have to be the same.

## Recommended Workflow

If you’re designing a new animation, start with the simple style and just 2–3 frames. Once the content looks right in game, switch to per-frame durations if you want more “feel” and pacing. Keeping animations defined in a dedicated file also makes them easy to reuse—one animation can power multiple showcases across different timers, giving your server a consistent visual style.
