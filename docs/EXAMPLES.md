# Examples

The integration uses standard Home Assistant services. It has no custom
services. The fan percentage shows the commanded speed, not a measured value.

## Fan control

Use these actions in **Developer tools** → **Actions**, or in automations
and scripts. Speeds below 10% do not spin the fan; use `fan.turn_off` to stop
it. Preset actions need a temperature sensor in the integration options.

Activate a preset (Silent, Default, or Performance):

```yaml
action: fan.set_preset_mode
target:
  entity_id: fan.argon_one_fan
data:
  preset_mode: silent
```

Set a manual speed:

```yaml
action: fan.set_percentage
target:
  entity_id: fan.argon_one_fan
data:
  percentage: 50
```

## Custom fan curve with an automation

The integration has no built-in custom curve; preset curves are fixed. This
regular Home Assistant automation controls the fan manually. A manual speed
change or `fan.turn_off` clears the active preset, so do not run a custom
curve and a preset schedule together. Adjust the thresholds, speed, and
sensor entity to your needs.

```yaml
alias: "Argon ONE: custom fan curve"
triggers:
  - trigger: numeric_state
    entity_id: sensor.system_monitor_processor_temperature
    above: 60
    id: warm
  - trigger: numeric_state
    entity_id: sensor.system_monitor_processor_temperature
    below: 54
    id: cool
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: warm
        sequence:
          - action: fan.set_percentage
            target:
              entity_id: fan.argon_one_fan
            data:
              percentage: 60
      - conditions:
          - condition: trigger
            id: cool
        sequence:
          - action: fan.turn_off
            target:
              entity_id: fan.argon_one_fan
```

## Preset schedule

This automation selects Silent at night and Default in the morning:

```yaml
alias: "Argon ONE: night and day presets"
triggers:
  - trigger: time
    at: "23:00:00"
    id: night
  - trigger: time
    at: "07:00:00"
    id: day
actions:
  - action: fan.set_preset_mode
    target:
      entity_id: fan.argon_one_fan
    data:
      preset_mode: "{{ 'silent' if trigger.id == 'night' else 'default' }}"
```

## High temperature alert

The case does not report the real fan speed, so this automation watches the
temperature sensor. Replace the sensor entity with your temperature sensor.

```yaml
alias: "Argon ONE: high temperature alert"
triggers:
  - trigger: numeric_state
    entity_id: sensor.system_monitor_processor_temperature
    above: 75
    for:
      minutes: 5
actions:
  - action: persistent_notification.create
    data:
      title: "Argon ONE: high temperature"
      message: >-
        Temperature is {{ states('sensor.system_monitor_processor_temperature') }} °C.
        Commanded fan speed is {{ state_attr('fan.argon_one_fan', 'percentage') if state_attr('fan.argon_one_fan', 'percentage') is not none else 'unknown' }}%.
```

## Enable Always ON on startup (Classic only)

The switch does not restore its state after a Home Assistant restart. This
automation sets Always ON each time Home Assistant starts:

```yaml
alias: "Enable Always ON on startup"
triggers:
  - trigger: homeassistant
    event: start
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.argon_one_always_on
```

## Dashboard card

Add this YAML to an **Entities** card:

```yaml
type: entities
title: Argon ONE
entities:
  - entity: fan.argon_one_fan
  - entity: switch.argon_one_always_on
```

Remove the switch entity on Pi 5 cases.
