# Argon ONE — Home Assistant Integration

[![GitHub release](https://img.shields.io/github/v/release/fix-parrot/argon-one)](https://github.com/fix-parrot/argon-one/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.9%2B-blue)](https://www.home-assistant.io/)

Custom integration for [Argon ONE](https://argon40.com/) Raspberry Pi cases.
Controls the built-in fan (speed 0–100%) and, on Classic cases, the power mode
via I2C bus. Supports automatic temperature-based fan control with preset modes
(Silent, Default, Performance). The integration does not read state from the
case: entities show the values sent to the hardware.

## Supported Cases

| Case | Raspberry Pi | Fan Control | Always ON Mode | Tested |
|---|---|---|---|---|
| Argon ONE V1 (Classic) | Pi 3 | ✅ | ✅ (via I2C) | ❌ [Help wanted](https://github.com/fix-parrot/argon-one/issues) |
| Argon ONE V2 (Classic) | Pi 4 | ✅ | ✅ (via I2C) | ✅ |
| Argon ONE V3 | Pi 5 | ✅ | ❌ (hardware jumper) | ✅ |
| Argon ONE V5 | Pi 5 | ✅ | ❌ (hardware jumper) | ❌ [Help wanted](https://github.com/fix-parrot/argon-one/issues) |

## Prerequisites

**Enable I2C** on your Raspberry Pi before installing the integration.

On Home Assistant OS, install the [HassOS I2C Configurator](https://community.home-assistant.io/t/add-on-hassos-i2c-configurator/264167)
add-on and click **Start**. The add-on enables I2C and reboots the system.
For a manual configuration, follow the [Home Assistant documentation](https://www.home-assistant.io/common-tasks/os).

Verify that the bus exists:

```bash
ls /dev/i2c-1
```

<!-- ha-marketplace:exclude-start -->
## Installation

[![Open Argon ONE in HACS or the Marketplace on your Home Assistant instance.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=fix-parrot&repository=argon-one&category=integration)

### Marketplace (Home Assistant 2026.11 or newer)

If the Marketplace does not list Argon ONE, add it from a link:

1. Go to **Settings** → **Marketplace**
2. Select **Add from link**
3. Enter `https://github.com/fix-parrot/argon-one`
4. Select **Integration** if the Marketplace asks for the type
5. Open **Argon ONE** and select **Install**
6. Finish the setup dialog

### HACS (Home Assistant 2026.10 or older)

1. Open HACS in Home Assistant
2. Click **Integrations** → **⋮** → **Custom repositories**
3. Add `https://github.com/fix-parrot/argon-one` as **Integration**
4. Search for **Argon ONE** and install
5. Restart Home Assistant

### Manual

Copy the `custom_components/argon_one` folder to your Home Assistant
`config/custom_components/` directory and restart.
<!-- ha-marketplace:exclude-end -->

## Configuration

### Initial setup

For a Marketplace install, the setup dialog opens after **Install**.

For HACS and manual installs:

1. Go to **Settings** → **Devices & Services** → **Add Integration**
2. Search for **Argon ONE**
3. Select your case type (Classic or Pi 5)
4. The integration validates the I2C connection and creates the device with
   the fan entity (and the Always ON switch on Classic cases)

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=argon_one)

### Temperature sensor (optional)

To enable preset modes, configure a temperature sensor:

1. Go to **Settings** → **Devices & Services** → **Argon ONE** → **Configure**
2. Select a temperature sensor entity
   (e.g., `sensor.system_monitor_processor_temperature`)
3. Save — the integration reloads and preset modes become available on the fan

Use a sensor with the **Temperature** device class that reports in °C. The
integration reads any numeric state as °C.

To disable presets, clear the sensor field and save.

## Entities

The integration creates entities under a single **Argon ONE** device:

| Entity | Entity ID | Case Types | Description |
|---|---|---|---|
| Fan | `fan.argon_one_fan` | All | Fan speed control 0–100% and preset modes |
| Switch | `switch.argon_one_always_on` | Classic only | Power mode: Always ON / Default |

### Fan

Controls the case fan speed as a percentage (0–100%). Speeds below 10% do not
spin the fan. Turning on without specifying speed sets 10%.

When a temperature sensor is configured, the fan supports three preset modes:

| Preset | Description |
|---|---|
| **Silent** | Fan stays off until 50 °C, ramps gradually, 100% at 75 °C |
| **Default** | Balanced curve — starts at 50 °C, wider speed range |
| **Performance** | Aggressive cooling — starts at 47 °C with higher speeds at each step |

A preset adjusts the speed in real time and decreases it only when the
temperature drops more than 2 °C below a threshold (hysteresis). A manual speed
change or `fan.turn_off` clears the preset. The fan restores its last speed,
on/off state, and preset after a restart; an active preset recomputes the
speed from the current temperature when the sensor is available. Preset curves
are fixed; for a custom curve, set the speed manually from an automation.

### Switch (Classic only)

Toggles the power mode:

- **ON** = Always ON (Pi starts automatically when power is applied)
- **OFF** = Default (button press required to start)

Not available on Pi 5 cases — use the hardware jumper instead.

### Services

The integration uses standard Home Assistant services: `fan.turn_on`,
`fan.turn_off`, `fan.set_percentage`, `fan.set_preset_mode`, `switch.turn_on`,
and `switch.turn_off`. The `switch.argon_one_always_on` entity exists only on
Classic cases (Pi 3/4). The integration has no custom services. See
[Examples](docs/EXAMPLES.md) for YAML.

## Documentation

- [Troubleshooting](docs/TROUBLESHOOTING.md) — I2C errors and preset problems
- [Examples](docs/EXAMPLES.md) — services, dashboards, and automations
- [Development guide](DEVELOPMENT.md) — setup, workflow, troubleshooting
- [Contributing](CONTRIBUTING.md) — how to report bugs and submit changes
- [Changelog](CHANGELOG.md) — version history
- [LLM agent rules](AGENTS.md) — code guidelines for AI-assisted development

## License

MIT
