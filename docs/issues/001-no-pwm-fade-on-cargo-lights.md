# Issue 001: Cargo lights don't fade — only the status LED does

**Status:** Resolved — Option A applied (status LED and MOSFET gate pins swapped)
**Affects:** `main.ino` — `fadeOn()` / `fadeOff()`
**Symptom:** The small status LED fades in and out smoothly, but the actual cargo bed lights snap on/off abruptly partway through the fade.

## Observed Behavior

When toggling the lights, the status LED (pin 0) ramps its brightness as expected, while the cargo lights driven through the MOSFET (pin 2) switch hard on/off with no visible fade. This was long assumed to be a power difference between the small LED and the high-current strip, but the strip and MOSFET are not the cause.

## Root Cause

The ATtiny85 only has hardware PWM on certain pins. Under the Arduino cores commonly used for this chip (ATTinyCore and similar), `analogWrite()` produces a real PWM signal only on:

- **Pin 0 (PB0)** — Timer0 OC0A
- **Pin 1 (PB1)** — Timer0 OC0B / Timer1 OC1A
- **Pin 4 (PB4)** — Timer1 (ATTinyCore only)

**Pin 2 (PB2) has no PWM output.** The Arduino core's `analogWrite()` falls back to plain digital behavior on non-PWM pins: values below the midpoint drive the pin LOW, values above drive it HIGH. So during a fade loop the MOSFET gate sits fully off until the brightness value crosses ~128, then snaps fully on (and the reverse when fading off).

The fade code itself is correct — it's writing identical values to both pins. The status LED fades because pin 0 has real PWM; the cargo lights don't because pin 2 doesn't.

## Possible Fixes

### Option A (recommended): Swap the status LED and MOSFET gate pins

Both fade already; only which physical pin does true PWM matters. Move the MOSFET gate to pin 0 (PB0, chip leg 5) and the status LED to pin 2 (PB2, chip leg 7):

```cpp
const int statusLedPin = 2;   // Status LED pin (no PWM — snaps on/off, acceptable for an indicator)
const int mosfetGatePin = 0;  // MOSFET gate control pin (hardware PWM)
```

Trade-off: the status LED then snaps instead of fading, which is fine for an indicator. **Requires rewiring:** swap the wires on chip legs 5 and 7.

### Option B: Move the MOSFET gate to pin 4 (PB4, chip leg 3)

Keeps the status LED fading too, since pins 0 and 4 both have PWM under ATTinyCore:

```cpp
const int mosfetGatePin = 4;  // MOSFET gate control pin (Timer1 PWM, ATTinyCore)
```

Trade-off: requires the ATTinyCore board package specifically (pin 4 PWM is not available on all cores) and rewiring the gate from leg 7 to leg 3.

### Option C: Software PWM on pin 2 (no rewiring)

Bit-bang the PWM in the fade loops with `digitalWrite()` and microsecond timing instead of `analogWrite()`. No hardware changes, but it adds code complexity, ties up the CPU during fades (they already block on `delay()`), and only fades during the transition — steady-state dimming would need a continuous software PWM loop. Only worth it if rewiring is impossible.

## Notes

- Whichever fix is chosen, update the pin table, wiring diagram, and Known Limitations section in [README.md](../../README.md), and the pin-assignment note in [AGENTS.md](../../AGENTS.md).
- Any pin change must be flagged clearly in the PR since it requires physically rewiring the installed controller (see AGENTS.md).
