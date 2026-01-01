# PowerShield – Single-Channel Power Monitor Prototype

PowerShield is a small hardware project to measure and display the power used by a simple test load (an LED) using an ESP32, an INA219 current/voltage sensor, and a 128×64 SSD1306 OLED. The goal is to build a reliable front panel for a future multi-channel power-monitoring system and to show clear evidence of debugging, iteration, and learning.

## Hardware

- ESP32S3 development board
- INA219 high-side current/voltage sensor (I²C)
- SSD1306 128×64 OLED display (I²C)
- GPIO5 status LED (OK/ERR blink patterns)
- LED + series resistor as the test load
- Breadboard + jumper wires

Typical readings for the test LED:
- Voltage: ~2.63–2.64 V
- Current: ~1.0–1.4 mA
- Power: ~3.7–3.9 mW

## What the firmware does

The Arduino sketch running on the ESP32:

1. Reads bus voltage, current, and power from the INA219 over I²C.
2. Classifies the circuit as **OK** or **ERR** using simple thresholds:
   - Voltage in [2.3 V, 3.0 V]
   - Current in [0.2 mA, 5.0 mA]
3. Drives a status LED on GPIO5:
   - OK: slow blink (200 ms ON, 1200 ms OFF)
   - ERR: fast blink (200 ms ON, 400 ms OFF)
4. Updates the SSD1306 OLED front panel with:
   - Voltage (V)
   - Current (mA)
   - Power (mW)
   - STATUS line (OK / ERR)
5. Prints comma-separated values to the Serial port:
   - `sample, voltage, current, power, STATUS`
   - This can be copied into a CSV/spreadsheet for simple logging.

## Key challenges and fixes

- **INA219 wired but reading 0 V / 0 mA**  
  The LED was powered directly from the GPIO instead of through the INA219 shunt. Re-routed the path as: GPIO5 → resistor → INA219 VIN+ → shunt → INA219 VIN− → LED → GND and confirmed with a multimeter.

- **“display does not name a type” compile errors**  
  Part of the OLED/Serial code was accidentally pasted outside `loop()`, so the compiler treated it as top-level declarations. Fix was to match all braces and keep display + Serial logic inside `loop()`.

- **Status LED looked constantly on**  
  Early blink timings were too fast (100 ms ON, 200 ms OFF), so it appeared solid. Slowing the OFF time to 1200 ms for OK and 400 ms for ERR made the patterns clearly visible.

- **Noisy readings vs. fixed thresholds**  
  Real readings jittered slightly, so tight thresholds caused false ERR states. The voltage and current ranges were widened to include noise while still detecting real faults like an open circuit.

## What I learned

- Hardware debugging needs measurement, not guesses: always confirm the wiring with continuity / voltage checks before blaming libraries or sensors.
- Breadboard layout affects debugging speed; a larger, cleaner layout reduces hidden wiring mistakes.
- A single misplaced brace in C++ can generate many confusing error messages; checking structure first is usually faster than hunting “mystery” bugs.
- Simple status indicators (like a heartbeat LED) dramatically improve the feel and usability of a small hardware prototype.
- Treating the project as daily micro-steps (verification sessions, tiny code tweaks, short logs) keeps momentum over weeks instead of stalling.

## Future work

- Add proper timestamped Serial logging and plot the data.
- Integrate SD card logging for longer runs.
- Add more channels (extra INA219s or a higher-current clamp sensor).
- Design a PCB and enclosure to replace the breadboard prototype.

## Media

This repository is paired with:
- A written portfolio document (PowerShield MIT submission).
- Photos and a short video demo showing:
  - Normal OK operation (OLED + slow-blink LED).
  - ERR state when the LED path is broken (OLED status change + fast-blink LED).
