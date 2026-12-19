# Macros & API

Once the world is ready, use `game.rutzDays`.

| Call | |
|---|---|
| `open()` | Opens the day planner (or brings it to the front). |
| `advance(days)` | GM: that many days pass by the plans (as the **Advance** button). |
| `sleep(hours)` | GM: everyone rests; the clock moves on that many hours (8 by default). |
| `plan(actor, slot)` | A character's plan: `[{ id, act, hours }]`. `slot`: `"base"` (every day, the default) or a weekday `0`–`6` (0 = Moonday). |
| `setPlan(actor, list, slot)` | Saves a plan in that shape. |
| `askCheck(activityId)` | GM: opens the **Request a check** window for an activity. |
| `check({ act, skills, dc, mode, actors })` | GM: posts a check card straight away. `mode`: `"each"`, `"rep"`, `"any"`, `"majority"`. For `act: "income"` add `income: { task, days, mult }`. |
| `date(seconds)` | The calendar date at a world time (now when left out): `{ key, year, month, monthName, day, weekday, dateText, short, time }`. |
| `activities()` | The planner's activities: `[{ id, name, icon, color, hours, kind, check }]`. |
| `foods`, `foodSource(key, qty)`, `foodOf(item)` | The food catalog other Rutz modules share. |
| `weather.now()` | Today's weather: `{ kind, roll, by, climate, season }`, or `null` while it is not decided. `weather.kinds` lists the kinds. |
| `weather.ask()`, `weather.roll()` | GM: posts the roll card / rolls at once. |
| `weather.open()`, `weather.show()` | Opens the weather window / shows the forecast on this screen. |
| `weather.brief()` | Today's weather in a few words: `{ kind, name, icon, band, bandName, deg, hi, lo, tip }` or `null`. |
| `clock.list()` | The deadline clocks this user sees: `[{ id, label, seconds, text, paused, hidden, total, until, untilText, due }]`. |
| `clock.create({ label, minutes })` | GM: makes a clock (`at`: a world time in seconds, in place of `minutes`). This module holds one. |
| `clock.add(id, minutes)`, `clock.pause(id)`, `clock.resume(id)`, `clock.remove(id)`, `clock.open()` | GM: changes a clock, or opens the window. |
| `edition` | `"lite"` in this module. |

Hooks:
- `rutzDaysReady` (the API) — when it is ready.
- `rutzDaysLived` `{ days, startDay, endDay, members: [{ id, name, hours }] }` — after days are lived; `hours` is hours by activity id.
- `rutzDaysWeather` (the weather state) — when today's weather is set.

Example — everyone plans 8 hours of Earn Income every day:
```js
for (const a of game.actors.party?.members ?? []) {
  await game.rutzDays.setPlan(a, [{ id: foundry.utils.randomID(), act: "income", hours: 8 }]);
}
```

Example — a Subsist check for the selected tokens:
```js
const actors = canvas.tokens.controlled.map(t => t.actor?.id).filter(Boolean);
game.rutzDays.check({ act: "subsist", actors });
```
