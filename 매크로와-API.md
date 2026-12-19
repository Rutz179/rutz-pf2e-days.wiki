# 매크로와 API

월드가 준비되면 `game.rutzDays`를 씁니다.

| 호출 | |
|---|---|
| `open()` | 하루 계획 창을 엽니다(열려 있으면 앞으로). |
| `advance(days)` | GM: 그만큼 날이 계획대로 지나갑니다(**진행** 버튼과 같음). |
| `sleep(hours)` | GM: 모두 쉽니다. 게임 시간이 그만큼 흐릅니다(기본 8). |
| `plan(actor, slot)` | 캐릭터의 계획: `[{ id, act, hours }]`. `slot`: `"base"`(매일, 기본값) 또는 요일 `0`–`6`(0 = 월요일). |
| `setPlan(actor, list, slot)` | 같은 모양으로 계획을 저장합니다. |
| `askCheck(activityId)` | GM: 그 활동의 **판정 요청** 창을 엽니다. |
| `check({ act, skills, dc, mode, actors })` | GM: 판정 카드를 바로 올립니다. `mode`: `"each"`, `"rep"`, `"any"`, `"majority"`. `act: "income"`이면 `income: { task, days, mult }`를 더합니다. |
| `date(seconds)` | 그 게임 시간의 달력 날짜(비우면 지금): `{ key, year, month, monthName, day, weekday, dateText, short, time }`. |
| `activities()` | 하루 계획 창의 활동: `[{ id, name, icon, color, hours, kind, check }]`. |
| `foods`, `foodSource(key, qty)`, `foodOf(item)` | 다른 Rutz 모듈과 함께 쓰는 음식 목록. |
| `weather.now()` | 오늘 날씨: `{ kind, roll, by, climate, season }`. 아직 정해지지 않았으면 `null`. `weather.kinds`는 날씨 종류 목록입니다. |
| `weather.ask()`, `weather.roll()` | GM: 굴림 카드를 올립니다 / 바로 굴립니다. |
| `weather.open()`, `weather.show()` | 날씨 창을 엽니다 / 이 화면에 예보를 띄웁니다. |
| `weather.brief()` | 오늘 날씨 요약: `{ kind, name, icon, band, bandName, deg, hi, lo, tip }` 또는 `null`. |
| `clock.list()` | 이 사용자가 보는 마감 시계: `[{ id, label, seconds, text, paused, hidden, total, until, untilText, due }]`. |
| `clock.create({ label, minutes })` | GM: 시계를 만듭니다(`minutes` 대신 `at`: 게임 시간 초). 이 모듈에서는 하나만 둡니다. |
| `clock.add(id, minutes)`, `clock.pause(id)`, `clock.resume(id)`, `clock.remove(id)`, `clock.open()` | GM: 시계를 바꾸거나 창을 엽니다. |
| `edition` | 이 모듈에서는 `"lite"`. |

훅:
- `rutzDaysReady`(API) — 준비되었을 때.
- `rutzDaysLived` `{ days, startDay, endDay, members: [{ id, name, hours }] }` — 날이 지나간 뒤. `hours`는 활동 id별 시간입니다.
- `rutzDaysWeather`(날씨 상태) — 오늘 날씨가 정해졌을 때.

예 — 모두 매일 수입 벌기 8시간:
```js
for (const a of game.actors.party?.members ?? []) {
  await game.rutzDays.setPlan(a, [{ id: foundry.utils.randomID(), act: "income", hours: 8 }]);
}
```

예 — 고른 토큰들에게 수렵·채집 판정:
```js
const actors = canvas.tokens.controlled.map(t => t.actor?.id).filter(Boolean);
game.rutzDays.check({ act: "subsist", actors });
```
