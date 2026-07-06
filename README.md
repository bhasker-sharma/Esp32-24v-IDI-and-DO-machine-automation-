# ESP32 24V DI/DO Automation Board

A custom PCB automation controller built around the ESP32 microcontroller, designed for industrial-grade 24V digital input (DI) and digital output (DO) applications. The board uses optocouplers for input isolation and relays for output switching.

---

## Overview

This project implements a compact I/O expansion board suitable for PLC-style automation tasks. It bridges 24V field-level signals (sensors, switches, actuators) and the 3.3V ESP32 logic domain through:

- **Optocoupler-isolated digital inputs** — safe reading of 24V field signals without risking the ESP32
- **Relay-driven digital outputs** — switching 24V loads from ESP32 GPIO via relay coils

The ESP32 handles logic, communication (Wi-Fi / BLE), and can expose the I/O over MQTT, Modbus, HTTP, or any custom protocol in firmware.

---

## Hardware

### PCB Design

| File | Tool |
|------|------|
| `pcb design/rellay_card.kicad_sch` | Schematic |
| `pcb design/rellay_card.kicad_pcb` | PCB layout |
| `pcb design/rellay_card.kicad_pro` | KiCad project |

Designed in **KiCad**.

### Key Components

| Block | Component | Purpose |
|-------|-----------|---------|
| MCU | ESP32 (WROOM / WROVER) | Main controller, Wi-Fi, BLE |
| DI isolation | PC817 / EL817 optocoupler | 24V → 3.3V signal isolation |
| DO switching | Relay module (5V coil) | Drive 24V loads |
| Relay driver | ULN2003 / transistor | GPIO → relay coil drive |
| Power | 24V → 5V DC-DC + 3.3V LDO | Board power supply |

### Input Circuit (DI)

Each digital input channel uses an optocoupler:

```
24V Field ──[R_series]──► Optocoupler LED ──► GND_field
                                  │
                          Optocoupler phototransistor
                                  │
                    3.3V ──[R_pull-up]──► ESP32 GPIO (INPUT_PULLUP)
```

The series resistor limits current through the optocoupler LED for 24V input.  
**Status:** Optocoupler circuit completed and verified.

### Output Circuit (DO)

Each digital output channel drives a relay coil via a transistor/ULN2003:

```
ESP32 GPIO ──► Base resistor ──► NPN transistor / ULN2003
                                        │ Collector
                                   Relay coil (5V)
                                        │
                                       GND
                    Flyback diode across relay coil (1N4007)
```

**Status:** Relay circuit under active debugging — see [Known Issues](#known-issues).

---

## Firmware

Located in the `firmware/` directory.

### Target Platform

- **MCU:** ESP32
- **Framework:** Arduino (via PlatformIO or Arduino IDE)
- **IDE:** VS Code + PlatformIO extension (recommended)

### Getting Started

1. Install [PlatformIO](https://platformio.org/) or Arduino IDE with ESP32 board support
2. Open the `firmware/` folder in VS Code
3. Connect the ESP32 via USB
4. Flash:

```bash
# PlatformIO
pio run --target upload

# Arduino IDE
# Select Board: ESP32 Dev Module, then Upload
```

### Planned Features

- [ ] MQTT-based I/O control and status reporting
- [ ] Web dashboard for real-time DI/DO monitoring
- [ ] Modbus TCP/RTU slave support
- [ ] OTA firmware update via Wi-Fi
- [ ] Configurable debounce on digital inputs
- [ ] Watchdog-based failsafe for relay outputs

---

## Project Structure

```
.
├── firmware/              # ESP32 firmware source
│   └── readme.md
├── pcb design/            # KiCad schematic and PCB layout
│   ├── rellay_card.kicad_sch
│   ├── rellay_card.kicad_pcb
│   ├── rellay_card.kicad_pro
│   └── .gitignore
├── .gitignore             # Root-level ignore rules
└── README.md
```

---

## Known Issues

- **Relay circuit** — Output switching has issues under investigation. Likely causes being evaluated:
  - Flyback diode orientation or missing diode
  - Insufficient base drive current for the relay driver transistor
  - Relay coil voltage mismatch (5V coil vs. available supply)
  - GPIO current sink/source capability

---

## Development Status

| Module | Status |
|--------|--------|
| Schematic — DI optocoupler | Complete |
| Schematic — DO relay driver | In progress / debugging |
| PCB layout | In progress |
| Firmware — basic GPIO | Pending |
| Firmware — MQTT | Planned |

---

## License

This project is open hardware. Schematics, PCB files, and firmware are released for personal and educational use.
