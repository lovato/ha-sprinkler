# ha-sprinkler 💧

**Every sprinkler controller is smart until it fails. This one is built to fail by watering.**

## How we got here

It started with the dumb original timer: it watered on schedule, rain or
shine, and asked no questions. Then came a Rachio — smart, weather-aware,
and entirely dependent on someone else's cloud, app, and account. When the
service hiccupped, the lawn paid for it.

So we built a homemade controller. That solved the cloud problem and
created new ones: maintenance nobody wanted, observability that showed
intentions rather than facts, and no way to abort a cycle once it started.

Home Assistant's Smart Irrigation integration does the evapotranspiration
math beautifully — but it is a calculator, not a controller. It does not
run zones in sun order, it has no fail-safe default when its inputs go
missing, it does not resume after a reboot mid-cycle, and there is no
"water more" button for a human standing in the yard.

This project is the delta: a Zigbee relay board, Smart Irrigation for the
durations, and a handful of scripts whose entire job is to make failure
boring.

## The one rule

> **Default: water. Intelligence only modulates or cancels.**

In peak summer heat, one missed day kills a lawn. So the system is built
backwards from most "smart" irrigation: a dumb schedule that always runs is
the floor, weather math can only shrink or skip it, and every failure mode
falls back to watering, never to silence.

## Before / after

| | Before (2020) | After |
|---|---|---|
| Brain | Homemade cloud controller | Home Assistant |
| Weather | Personal weather station API | Open-Meteo, free & legal |
| Actuator | Homemade Arduino | MHCOZY Zigbee 4ch relay |
| Knows it watered? | No, only that it *intended* to | Yes, relay history + logbook |
| Extra watering | Edit a saved test event | Pick zones + minutes, press button |
| Abort | Not possible | STOP ALL, GO/STOP per zone |
| Monthly cost | Cloud bill | $0 |

## How a cycle works

Zones run in the order the sun hits them, finishing around sunrise + 1h,
while it is still cool:

```
Frontyard ──▶ Blackberry Yard ──▶ Backyard ──▶ Sideyard
   (sun first)                                  (sun last)
        30s gap between zones: pressure settles, 24V supply is not split
```

Duration per zone comes from **Smart Irrigation** (FAO-56 evapotranspiration,
per-zone water bucket, Open-Meteo data). In winter it calculates ~5 seconds
per zone. Correct. If the sensor is zero, invalid, or the weather is gone,
the script falls back to calibrated defaults (10/5/3/12 min) and waters.

Everything tunable is a slider in Home Assistant: zone gap, per-zone
defaults, max minutes per zone, sunrise offset, extra-watering minutes.
No magic numbers in code.

## "Molhar mais" (water more)

Someone in the house says the lawn needs more. Instead of editing a saved
test event named `Test10min`, the dashboard has zone toggles + a minutes
slider + one button, like picking rooms on a robot vacuum. Debug GO/STOP
per zone is there too, for calibration without taking a shower against
a timer.

## Failure is a feature

| Scenario | What happens |
|---|---|
| HA reboots 2h before cycle | Nothing. Cycle runs normally. |
| HA reboots 1 min before | Cycle runs late instead of being skipped. |
| HA reboots mid-cycle | Watchdog cuts the stuck zone; "done today" flags resume the rest on startup. |
| Relay stuck ON | Relay board lives behind a Zigbee smart plug: cut power, all relays drop by physics, valves close. |
| Weather API down | Default durations. Water anyway. |
| Two zones at once | Impossible: device interlock + gap between zones. |

A watchdog also kills any relay left on past the configured cap + 5 min,
whoever turned it on, and sends a push. It is a fuse, not a feature.

## What Home Assistant gave us for free

- **Smart Irrigation** for the ET math we did not want to reinvent.
- **Recorder, history graph, logbook**: facts, not intentions. The old logs
  showed what the controller *planned*; HA shows what *ran*.
- **Helpers** for every tunable, **scripts/automations** for the delta:
  sun-order scheduling, extra watering, abort, watchdog, resume.

## Status

Mock-tested on a desk relay in winter, which is exactly when you should
migrate irrigation: months to validate before summer makes it matter.
Next: install, per-zone area/flow calibration, skip conditions
(wind/cloud/cold), anti-soak cycles.

## Steal this

MIT. The numbers are for one yard in Vancouver, WA; the fail-safe shape
is the part worth copying.
