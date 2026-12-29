# ha-sprinkler 💧

**Every sprinkler controller is smart until it fails. This one is built to fail by watering.**

## How we got here

It started with the dumb original timer: it watered on schedule, rain or
shine, and asked no questions. A friend had a Rachio and I liked what it
did, I just did not want to invest in one.

So we built a homemade controller instead. That created its own problems:
maintenance nobody wanted, observability that showed intentions rather
than facts, and no way to abort a cycle once it started.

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
Zone 01 ──▶ Zone 02 ──▶ Zone 03 ──▶ Zone 04
(sun first)                         (sun last)
        30s gap between zones: pressure settles, 24V supply is not split
```

Duration per zone comes from **Smart Irrigation** (FAO-56 evapotranspiration,
per-zone water bucket, Open-Meteo data). In winter it calculates ~5 seconds
per zone. Correct. If the sensor is zero, invalid, or the weather is gone,
the script falls back to calibrated defaults (10/5/3/12 min) and waters.

Everything tunable is a slider in Home Assistant: zone gap, per-zone
defaults, max minutes per zone, sunrise offset, extra-watering minutes.
No magic numbers in code.

## When your wife says the lawn needs more water

Someone in the house says the lawn needs more. Instead of editing a saved
test event, the dashboard has zone toggles + a minutes slider + one button,
like picking rooms on a robot vacuum. Debug GO/STOP per zone is there too,
for calibration without taking a shower against a timer.

## Failure is a feature

| Scenario | What happens |
|---|---|
| HA reboots 2h before cycle | Nothing. Cycle runs normally. |
| HA reboots 1 min before | Cycle runs late instead of being skipped. |
| HA reboots mid-cycle | Watchdog cuts the stuck zone; "done today" flags resume the rest on startup. |
| Relay stuck ON | Relay board lives behind a Zigbee smart plug: cut power, all relays drop by physics, valves close. |
| Weather API down | Default durations. Water anyway. |
| Two zones at once | Impossible: device interlock + gap between zones. |

There are two watchdogs. The software watchdog cuts any relay left on past
the configured cap + 5 min, whoever turned it on, and sends a push
notification. The hardware watchdog is the smart plug: cut power to the
relay board and every relay drops by physics, so the valves close even if
the relay itself is stuck. It is a fuse, not a feature.

## What Home Assistant gave us for free

- **Smart Irrigation** for the ET math we did not want to reinvent.
- **Recorder, history graph, logbook**: facts, not intentions. The old logs
  showed what the controller *planned*; HA shows what *ran*.
- **Helpers** for every tunable, **scripts/automations** for the delta:
  sun-order scheduling, extra watering, abort, watchdog, resume.

## Where Smart Irrigation stops, and this project starts

Smart Irrigation does the hard part well: the evapotranspiration math, the
per-zone water bucket, and turning weather into a duration. We did not want
to reinvent any of that, and we are grateful it exists. What follows is the
layer we built on top of it for our yard — less a list of complaints than a
set of feature-request candidates that might be useful upstream, in Smart
Irrigation itself or in Home Assistant more generally.

1. **Sunrise-relative scheduling.** The cycle is planned backwards from
   sunrise plus a configurable offset, so watering finishes by then rather
   than starting at a fixed clock time, while the air is still cool and
   evaporation is low. Zones run in an explicit order by
   sun exposure — the zones the sun reaches first go first, because zones
   dry at different rates — with a
   configurable gap between zones so water pressure can recover.
2. **Fail-safe fallback.** Per-zone default minutes are used only when the
   calculation is unavailable. A calculated zero means skip, and is never
   quietly replaced by a default: unavailable is not the same as
   zero, and in peak heat one missed day can kill a lawn, so missing data
   should water while a deliberate zero should not.
3. **Skip rules as sliders.** Cold days (maximum temperature below a
   threshold), forecast rain, wind, and a minimum zone runtime are all
   tunable from the dashboard, so the household can adjust the rules
   without editing automations. An ET deficit alone would happily
   water in the middle of winter; these rules are the common-sense veto.
4. **A 7-day sprinkling forecast.** The dashboard simulates each zone's
   bucket forward through the coming week's forecast, so "will it water
   tomorrow?" has a visible answer
   instead of a guess — a sanity check you can eyeball days ahead.
5. **Extra watering.** Per-zone toggles plus a minutes slider, for the
   days someone in the house says the lawn needs more: a human override
   that does not require editing the automation.
6. **A watchdog for stuck relays.** A relay left on past its cap is cut
   off and reported, and the relay board sits behind a smart plug that can
   hard-shut-down power to every valve at once. A stuck relay is
   not a nuisance, it is a flood, so the last resort is cutting power.
7. **Resume after a reboot.** Per-zone "done" flags let an interrupted
   cycle resume where it left off instead of starting over or being
   skipped entirely when a reboot lands mid-cycle.
8. **History and logbook as fact, not intention.** The dashboard shows
   what actually ran and for how long, which is what you want when you are
   standing in a dry (or flooded) yard asking what happened. Intention is
   what the schedule meant to do; history is what the yard actually got.

If any of these would be welcome upstream, we would be happy to help shape
them into feature requests or pull requests. Until then, they live here as
automations, scripts, helpers, and dashboard cards on top of Smart
Irrigation's math.

## Bill of materials

| Item | Role |
|---|---|
| Home Assistant | Brain, history, dashboard |
| Smart Irrigation integration via HACS | ET math, Open-Meteo |
| MHCOZY 4-channel Zigbee relay | Drives 24VAC valves, interlock |
| Zigbee coordinator / ZHA | Relay link |
| Zigbee smart plug / outlet | Hard shutdown power-cycle if relay sticks |
| Existing sprinkler valves + 24VAC transformer | The wet part |
| Optional: phone with HA app | Watchdog push |

## Status

Mock-tested on a desk relay in winter, which is exactly when you should
migrate irrigation: months to validate before summer makes it matter.
Next: install, per-zone area/flow calibration, skip conditions
(wind/cloud/cold), anti-soak cycles.

## Steal this

MIT. The numbers are for one yard; the fail-safe shape is the part worth
copying.

## Want one like this?

Open an issue or get in touch. Happy to help you adapt it to your yard, your relay board, and your failure modes.

## Will it water tomorrow?

The dashboard answers that with a 7-day sprinkling forecast table: for each
of the next seven days, the forecast rain, max temperature, ET0
(evapotranspiration), and the planned watering minutes per zone
(Zone 01 / Zone 02 / Zone 03 / Zone 04), or "skip" when nothing is needed.

Smart Irrigation only knows today's deficit: it tracks each zone's water
bucket now, not where that bucket is heading. So the forecast card simulates
the bucket forward day by day. Each morning, a zone with a deficit is planned
to water enough to cover it, which resets that deficit; then the simulated
bucket moves by the day's weather:

```
bucket += rain - ET0
```

Rain pushes the bucket up and can skip a cycle entirely; a hot, dry stretch
drains it and the planned minutes grow. The weather comes from the free
Open-Meteo daily forecast (precipitation, max temperature, and FAO ET0),
pulled into Home Assistant by a REST sensor that refreshes hourly, so the
table is recalculated hourly as the forecast changes.

It is an estimate, not a promise: the real cycle still runs off Smart
Irrigation's actual bucket at dawn. But as a sanity check it is hard to beat
— if rain is coming, the table says "skip"; if a heat wave is coming, you
can see the minutes climb days ahead and confirm the system will do the
right thing before it has to.

If the weather data ever goes missing, the per-zone fallback defaults are
sliders on the dashboard, defaulting to 10 min per zone, so a zone still
waters a sane amount instead of not at all.

