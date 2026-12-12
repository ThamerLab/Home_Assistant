# 🚿 Bathroom Occupancy — Lights & Exhaust Fan

<p align="center">
  <img src="../../../assets/bathroom-occupancy.svg" alt="Bathroom Occupancy Lights and Exhaust Fan" width="100%">
</p>

File: `bathroom_occupancy_lights_fan.yaml`

This Blueprint is intentionally self-contained. **No helper entities are required.**

You only select:

- Occupancy / motion sensors.
- Day Lights (one or more lights).
- Night Lights (one or more gentle lights).
- Exhaust fan targets.
- The timing and safety options you want.

Everything else is handled inside the Blueprint.

## What It Supports

- One or more occupancy/motion sensors.
- Aggregate occupancy: any sensor ON = occupied; all sensors OFF = vacant.
- Optional automatic light ON.
- Configurable day/night lighting window, including overnight periods.
- At night, turns ON Night Lights and turns OFF day-only lights.
- During the day, turns ON the union of Day Lights and Night Lights.
- Optional automatic fan ON.
- Immediate automatic light and fan startup (no ON delays).
- Independent Light OFF and Fan OFF delays.
- Forgotten-light safety timeout while the bathroom is already vacant.
- Forgotten-fan safety timeout while the bathroom is already vacant.
- Configurable startup and shutdown verification.
- Home Assistant startup reconciliation.
- Fan entities and relay-style switch entities.
- No ownership helper.
- No Toggle helper.
- No input_boolean setup.

## Inputs

| Input | Default | Purpose |
|---|---:|---|
| Occupancy / Motion Sensors | — | Any ON means occupied; all OFF means vacant |
| Day Lights | — | Select one or more daytime lights (`light` only) |
| Night Lights | — | Select one or more night lights (`light` only); included in daytime lighting |
| Night Lighting Start | 23:00 | Start of low-light-only automatic lighting |
| Night Lighting End | 08:00 | End of low-light-only automatic lighting |
| Exhaust Fan / Relay Switch | — | Fan or switch entities controlled by the Blueprint |
| Automatically Turn On Lights | ON | Enables occupancy-based automatic light startup |
| Automatically Turn On Fan | ON | Enables occupancy-based automatic fan startup |
| Light OFF Delay | 90 sec | Continuous vacancy before lights are turned OFF |
| Fan OFF Delay | 420 sec | Continuous vacancy before fan is turned OFF |
| Forgotten Light Safety | ON | Protects against a light being switched ON while the bathroom is already vacant |
| Forgotten Light Safety Timeout | 1800 sec | Maximum continuous vacant ON time before safety shutdown |
| Forgotten Fan Safety | ON | Protects against a fan being switched ON while the bathroom is already vacant |
| Forgotten Fan Safety Timeout | 3600 sec | Maximum continuous vacant ON time before safety shutdown |
| Startup Verification | 10 sec | Time allowed for automatic ON to be confirmed |
| Shutdown Verification | 15 sec | Time allowed for OFF to be confirmed |
| Home Assistant Startup Reconcile Delay | 30 sec | Delay before restoring OFF protection after HA starts |

## Step-by-Step Execution

### Step 1 — Aggregate Occupancy

The Blueprint combines all selected sensors into one logical bathroom state:

- **Occupied:** at least one selected sensor is ON.
- **Vacant:** every selected sensor is OFF.

A sensor becoming OFF while another sensor remains ON does not count as vacancy.

### Step 2 — Immediate Day/Night Lighting

When aggregate occupancy changes to occupied and automatic light ON is enabled, lighting starts immediately.

- **Inside Night Lighting Start → Night Lighting End:** turn ON Night Lights and turn OFF any day-only lights.
- **Outside that window:** turn ON all Day Lights and Night Lights (duplicates are removed).

The default night window is **23:00 → 08:00** and crosses midnight. Equal start and end times disable night mode. The mode is chosen at the start of occupancy; crossing a time boundary alone does not switch lights during an occupied visit.

Startup Verification checks the expected lighting states and creates a diagnostic notification if they are not confirmed.

### Step 3 — Immediate Fan Start

The fan starts independently and immediately when aggregate occupancy changes to occupied, if automatic fan ON is enabled. Fan/switch targets are verified as before.

### Step 4 — Normal Vacancy Shutdown

The Blueprint has two independent vacancy triggers:

- Full vacancy must remain true for Light OFF Delay before the Light OFF action fires.
- Full vacancy must remain true for Fan OFF Delay before the Fan OFF action fires.

Because the delays live in the triggers as `for:` durations, returning occupancy before a timer completes resets that timer automatically.

Light shutdown always turns OFF **all** Day Lights and Night Lights, regardless of which lighting mode started them.

### Step 5 — Manual ON During an Occupied Visit

If the user manually turns a selected light or fan ON while the bathroom is occupied, no special setup is needed.

Once the bathroom becomes fully vacant, the same normal Light OFF Delay or Fan OFF Delay applies.

The Blueprint intentionally treats the bathroom state as the source of truth instead of trying to track who pressed the ON button.

### Step 6 — Manual ON While the Bathroom Is Already Vacant

This is the forgotten-device protection.

If any selected day or night light is ON while:

- The bathroom is fully vacant.
- Forgotten Light Safety is enabled.

the condition must remain true continuously for the Forgotten Light Safety Timeout. If occupancy does not return, the Blueprint turns the light OFF.

The fan uses the same design with its own independent safety timeout.

This protects against switching a light or fan ON manually and forgetting it.

### Step 7 — Returning Occupancy

If occupancy returns:

- The normal vacancy OFF actions re-check occupancy before changing devices.
- Forgotten-device safety template timers stop because the bathroom is no longer vacant.
- Automatic ON behavior can run again immediately.

The Blueprint uses `mode: parallel` so safety checks and independent device timers do not cancel one another.

### Step 8 — Home Assistant Restart

Home Assistant `for:` trigger timers do not survive a restart or automation reload.

The Blueprint includes a Home Assistant startup trigger:

1. Wait Home Assistant Startup Reconcile Delay.
2. Confirm the bathroom is fully vacant.
3. Turn the selected lights and fan targets OFF as a simple restart recovery.
4. If occupancy is active or any sensor is unknown/unavailable, no startup-reconcile shutdown occurs.

An automation reload does not fire the Home Assistant startup trigger. After a reload, the normal `for:` timers begin again only after the corresponding template has first gone false and then true. This is the main tradeoff of keeping the Blueprint completely helper-free.

## Why There Are No Helpers

The previous design used ownership helpers to distinguish between automation-started and manually started devices.

That is technically possible, but it makes setup harder and is not necessary for the desired bathroom behavior.

The simplified rule is easier to understand:

> **If the bathroom is occupied, keep the selected devices available according to the ON settings. If the bathroom is vacant, use the configured OFF timings. If something is manually switched ON while already vacant, the forgotten-device safety timeout protects against leaving it ON indefinitely.**

No extra entities are needed.

## Multiple Sensors

Multiple sensors are fully supported.

Example:

- Door-side motion sensor = OFF.
- Shower-area presence sensor = ON.

The bathroom remains Occupied because at least one sensor is still ON.

Only when **all** selected sensors are OFF does the normal vacancy cycle begin.

Unknown or unavailable sensors are not treated as OFF, which makes automatic shutdown conservative when occupancy information is uncertain.

## Night Window Examples

With the default `23:00 → 08:00`:

- 22:59:59 → all day and night lights.
- 23:00:00 → Night Lights only.
- 00:00:00 → Night Lights only.
- 07:59:59 → Night Lights only.
- 08:00:00 → all day and night lights.

The start time is inclusive and the end time is exclusive.

## Suggested Starting Values

### Main Bathroom

- Light OFF Delay: 90 sec.
- Fan OFF Delay: 420 sec.
- Forgotten Light Safety: 30 min.
- Forgotten Fan Safety: 60 min.

### Guest Bathroom

- Light OFF Delay: 120 sec.
- Fan OFF Delay: 600 sec.
- Forgotten Light Safety: 30 min.
- Forgotten Fan Safety: 60 min.

These are starting points only. Every meaningful timing value is configurable.

## 100-case Logic Test

The repository runs:

`tests/test_bathroom_logic.py`

It executes exactly 100 deterministic scenarios covering:

- Automatic light enabled/disabled.
- Automatic fan enabled/disabled.
- Immediate ON behavior without configurable delays.
- Different OFF delays.
- Different forgotten-device safety timeouts.
- Safety enabled/disabled.
- Night windows that cross midnight.
- Exact night-window boundary behavior.
- Manual pre-existing device states.
- Manual ON while vacant.
- Re-entry before shutdown.
- Home Assistant startup reconciliation.

## Safe Live-Test Checklist

1. Import the Blueprint.
2. Select the bathroom sensors, lights, and fan.
3. Confirm both automatic ON options are enabled and configure Day Lights, Night Lights and the time window.
4. Temporarily use Light OFF Delay = 10 sec and Fan OFF Delay = 20 sec.
5. Enter and confirm both devices start.
6. Leave and confirm they stop at the configured times.
7. Re-enter before a timer expires and confirm the pending shutdown does not turn the device OFF.
8. While the bathroom is vacant, manually turn the light ON and verify Forgotten Light Safety.
9. Repeat for the fan.
10. Restore your production timing values after supervised testing.

## Updating an Existing Installation

Re-import the same Blueprint URL and review existing automations. The night-light field now accepts multiple lights; reselect or save the desired night lights. Old scalar night-light inputs are normalized internally. The Light ON Delay and Fan ON Delay settings are no longer used. OFF delays, safety timeouts, auto-ON toggles and verification options retain their existing input keys.

The motion selector shows motion, occupancy and presence binary sensors. Lighting selectors show lights only. The fan selector shows fan entities and switches to support relay-controlled fans; generic switches cannot automatically be identified as exhaust fans.

## Import

```text
https://raw.githubusercontent.com/ThamerLab/Home_Assistant/main/blueprints/automation/bathroom/bathroom_occupancy_lights_fan.yaml
```

[![Import Bathroom Occupancy](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FThamerLab%2FHome_Assistant%2Fmain%2Fblueprints%2Fautomation%2Fbathroom%2Fbathroom_occupancy_lights_fan.yaml)
