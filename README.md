# Ford Cargo Bed Light Controller

A custom ATtiny85-based controller for aftermarket cargo bed lights, designed to provide a factory-style look and feel for Ford trucks without built-in cargo light support.

## Overview

This project adds intelligent control to cargo bed lights using an ATtiny85 microcontroller. It features smooth fade effects, button control, and automatic timeout functionality to prevent battery drain. The entire firmware lives in a single Arduino sketch: [`main.ino`](main.ino).

## Features

- **Smooth Fade Effects**: Fade-in and fade-out transitions (see [Known Limitations](#known-limitations) regarding the MOSFET output)
- **Button Toggle Control**: Simple on/off control via a single button
- **Auto-Timeout**: Automatically turns off lights after 10 minutes to preserve battery life
- **Status LED**: Visual indicator mirroring the cargo light state
- **Debounced Input**: Reliable button operation without false triggers (50 ms debounce)

## Hardware Requirements

- ATtiny85 microcontroller
- Logic-level N-channel MOSFET (for switching high-current LED strips)
- Momentary push button switch
- Status LED (optional, for visual feedback)
- Resistors as needed (LED current limiting, MOSFET gate resistor)
- Cargo bed LED strips/lights (12V)

## Pin Configuration

| Arduino Pin | ATtiny85 Pin | Function | Description |
|-------------|--------------|----------|-------------|
| 0 | PB0 (leg 5) | Status LED | Small indicator LED showing system state (hardware PWM) |
| 1 | PB1 (leg 6) | Button Input | Push button for on/off control (active low, internal pull-up) |
| 2 | PB2 (leg 7) | MOSFET Gate | Output controlling cargo lights via MOSFET |

## Wiring Diagram

```
ATtiny85
   |
   ├─ Pin 0 ──[Resistor]── Status LED ── GND
   |
   ├─ Pin 1 ── Button ── GND
   |
   └─ Pin 2 ── MOSFET Gate
                  |
              MOSFET Drain ── LED Strip ── 12V+
                  |
              MOSFET Source ── GND
```

## Operation

1. **Turning On**: Press the button once. Lights fade on over approximately 250 ms
2. **Turning Off**: Press the button again. Lights fade off smoothly
3. **Auto-Timeout**: If left on, lights automatically fade off after 10 minutes

## Configuration

You can adjust these parameters at the top of `main.ino` to customize behavior:

```cpp
const int fadeDelay = 5;              // Delay between fade steps in ms (lower = faster)
const int fadeSteps = 50;             // Number of fade steps (higher = smoother)
const unsigned long timeoutDuration = 600000;  // Auto-off time in milliseconds (10 min)
unsigned long debounceDelay = 50;     // Button debounce time in milliseconds
```

## Programming the ATtiny85

1. Install ATtiny board support in the Arduino IDE (e.g. [ATTinyCore](https://github.com/SpenceKonde/ATTinyCore))
2. Select **Tools > Board > ATtiny25/45/85**
3. Select **Tools > Processor > ATtiny85**
4. Select **Tools > Clock > Internal 8 MHz**
5. Connect your ISP programmer (USBtinyISP, Arduino as ISP, etc.)
6. Burn the bootloader once to set the clock fuses, then upload the sketch

## Installation in Ford F150

1. Mount the ATtiny85 circuit in a weatherproof enclosure
2. Connect to cargo bed lights
3. Run button wire to desired location (recommend near bed access or tailgate)
4. Connect to vehicle 12V+ (use a fused connection to accessory power)
5. Ground to chassis

**Note**: Ensure all connections are properly insulated and sealed against moisture. The ATtiny85 needs a regulated 5V (or stable ~3–5.5V) supply — do not feed it raw automotive 12V directly.

## Known Limitations

- **No hardware PWM on pin 2**: On common ATtiny85 Arduino cores, hardware PWM via `analogWrite()` is only available on pins 0 and 1 (and pin 4 with ATTinyCore). Calling `analogWrite()` on pin 2 falls back to digital on/off, so in practice the status LED (pin 0) fades smoothly while the main lights switch abruptly partway through the fade. To get a true fade on the cargo lights, move the MOSFET gate to a PWM-capable pin (e.g. pin 4 on ATTinyCore) or swap the status LED and gate assignments.
- **Blocking fades**: `fadeOn()`/`fadeOff()` use `delay()`, so button presses during a fade (~250 ms) are ignored.
- **No sleep mode**: The ATtiny85 idles awake, drawing a small standby current (<1 mA).

## Power Consumption

- **Active (lights on)**: Depends on connected LED strip current
- **Standby**: <1 mA (ATtiny85 sleep mode not currently implemented)

## Future Enhancements

Potential improvements for future versions:
- Move the MOSFET gate to a hardware PWM pin for a true fade on the main lights
- Sleep mode for even lower standby power consumption
- Integration with door switches for automatic activation
- Adjustable brightness levels
- Memory to recall last brightness setting

## Safety Notes

⚠️ **Important Safety Information**:
- Use appropriate gauge wire for LED strip current requirements
- Install an inline fuse for fire safety
- Ensure the MOSFET is rated for the current draw of the lights
- Properly heat-sink the MOSFET if necessary
- Keep all electronics away from moisture

## License

This project is open source. Feel free to modify and adapt for your own use.

## Acknowledgments

Designed for Ford truck owners who want factory-quality cargo lighting control without factory pricing but with factory-like (or better) function.

---

**Questions or Issues?** Feel free to open an issue or submit a pull request with improvements!
