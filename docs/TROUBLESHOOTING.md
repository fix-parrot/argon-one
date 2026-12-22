# Troubleshooting

## I2C bus not available

The setup shows **I2C bus not available. Please enable I2C and restart.**

1. Enable I2C and reboot the host. See [Prerequisites](../README.md#prerequisites).
2. Check that `/dev/i2c-1` exists.
3. Add the integration again.

## Argon ONE case not detected

The setup shows **Argon ONE case not detected on I2C bus. Check connection.**

1. Check that the board is fully seated on the GPIO pins.
2. Check that I2C is enabled and `/dev/i2c-1` exists.
3. Restart Home Assistant and try again.
4. If the error continues, enable debug logging and check the log:

   ```yaml
   logger:
     default: warning
     logs:
       custom_components.argon_one: debug
   ```

## The integration becomes unavailable

An I2C error sets the affected entity to **Unavailable** and logs an `OSError`.
Check the hardware connection, then restart Home Assistant or reload the
integration. A fan with an active preset can also recover when its temperature
sensor updates.

## Preset modes are missing

Preset modes need a temperature sensor. Open
**Settings** → **Devices & Services** → **Argon ONE** → **Configure** and
select a sensor. Clear the field to disable presets.

## A preset does not change the speed

The integration keeps the current speed when the sensor state is
`unavailable`, `unknown`, missing, or not a number. Check that the sensor
entity exists and shows a numeric value in °C.

## Always ON is missing

The **Always ON** switch exists only for Classic cases. Pi 5 cases use a
hardware jumper. If the case type is wrong, remove the integration entry
and add it again.

## I cannot add the integration

The integration allows one configuration entry. If an entry already exists,
Home Assistant reports **Already configured. Only a single configuration is
possible.** Remove the existing **Argon ONE** entry under **Settings** →
**Devices & Services** and add it again.
