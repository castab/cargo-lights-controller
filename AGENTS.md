# AGENTS.md

Guidance for AI coding agents (and new contributors) working in this repository.

## Project Summary

Firmware for a Ford truck cargo bed light controller built on an ATtiny85. A push button toggles a 12V LED strip through a MOSFET, with fade transitions, a status LED, and a 10-minute auto-off timeout. See [README.md](README.md) for hardware details, wiring, and flashing instructions.

## Repository Layout

- `main.ino` — the entire firmware, a single Arduino sketch. There are no libraries, no other source files, and no submodules.
- `README.md` — user-facing documentation (hardware, wiring, configuration, flashing).
- `AGENTS.md` — this file.

## Build & Test

- There is **no build system, CI, or test suite** in this repo. The sketch is compiled and flashed from the Arduino IDE (or `arduino-cli`) targeting the ATtiny25/45/85 board with the ATtiny85 processor and the internal 8 MHz clock.
- To compile-check headlessly with `arduino-cli` (requires the [ATTinyCore](https://github.com/SpenceKonde/ATTinyCore) board package):
  ```sh
  arduino-cli compile --fqbn ATTinyCore:avr:attinyx5 .
  ```
  Note: the Arduino toolchain expects the sketch filename to match its folder name; `arduino-cli` versions that enforce this may require copying `main.ino` into a folder named `main/` to compile.
- You generally cannot verify behavior at runtime — changes are validated on real hardware by the maintainer. Prioritize careful reasoning about the code and keep changes small and reviewable.

## Hardware Constraints to Keep in Mind

- **Target is an ATtiny85**: 8 KB flash, 512 B RAM, 5 usable I/O pins. Avoid heavy libraries, `String`, floating point, and anything that bloats flash.
- **Pin assignments are physical wiring**: pin 0 = MOSFET gate (hardware PWM), pin 1 = button (active low, `INPUT_PULLUP`), pin 2 = status LED (no PWM, snaps on/off). Do not reassign pins casually — it requires the maintainer to rewire hardware. If a change requires new pin assignments, call it out explicitly.
- **PWM availability**: hardware `analogWrite()` PWM exists only on pins 0 and 1 (plus 4 on ATTinyCore). Pin 2 is not PWM-capable; `analogWrite()` there degrades to digital on/off. The MOSFET gate is intentionally on pin 0 so the cargo lights get a true fade; the status LED is on pin 2 and snaps instead of fading, which is an accepted trade-off for an indicator.
- **Timing**: `millis()` rollover (~49 days) is already handled correctly via subtraction (`millis() - last >= interval`); preserve that pattern in any timing code.

## Code Conventions

- Plain Arduino C++ in a single sketch file; keep it that way unless there's a strong reason to split.
- Tunable behavior (fade speed, timeout, debounce) lives in named constants at the top of `main.ino`. Add new tunables there, and mirror them in the README's Configuration section.
- Comment style is explanatory and beginner-friendly; match it.
- Keep the README's pin table, configuration snippet, and Known Limitations section in sync with the code whenever you change `main.ino`.

## Pull Requests & Commits

- Small, focused commits with descriptive messages.
- Since nothing here can be regression-tested automatically, PR descriptions should explain *why* the change is safe and how it was (or should be) verified on hardware.
