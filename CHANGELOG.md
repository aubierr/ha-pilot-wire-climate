# Changelog

The release workflow publishes the section matching the pushed tag
(tag `v1.4.0`: section `## 1.4.0`).

## Unreleased

- Merge upstream 1.3.0: brand icons and marketplace categories.

## 1.3.0-beta.2 - 2026-12-02

**Test pre-release** of this fork, not an official release. It contains the changes proposed upstream in faizpuru/ha-pilot-wire-climate#24, on top of 1.3.0-beta.1.

### New

- **Turn on in the last preset** (option, off by default). When enabled, turning the thermostat on restores the preset that was active before turning off, kept across Home Assistant restarts. Without a known last preset, the default preset is used as before. YAML: `restore_last_preset: true`.

### Fixes

- **Power sensors in kW** are converted to W before being compared to the power threshold. Before, a sensor in kW never reported "heating".
- **Turning on a radiator that is already heating** no longer switches it back to the default preset (e.g. a radiator in Eco stays in Eco after "turn on" from a voice assistant or an automation). To force a preset, use `set_preset_mode`.
- **Removing the helper unhides the select entity** that was hidden when the helper was created.
- **Naming**: a thermostat without a device (e.g. on an `input_select`) is named after the helper instead of "Thermostat", so several helpers no longer give `climate.thermostat_2`, `_3`… Existing entity ids are unchanged; only the displayed name of those thermostats changes.

### Improvements

- The default preset dropdown is translated (English/French).
- The state is written once on startup instead of up to 4 times.

## 1.3.0-beta.1 - 2026-12-02

**Test pre-release** of this fork, not an official release. It contains the changes proposed upstream in faizpuru/ha-pilot-wire-climate#20, #21 and #22.

### New

- **Optional per-preset setpoints** (faizpuru/ha-pilot-wire-climate#17). A new **Radiator setpoints** section in the configuration, collapsed and empty by default, takes the temperature set on the radiator for each preset. The thermostat then shows the setpoint of the active preset as its target temperature, and setting a temperature switches to the preset whose setpoint is closest. Without setpoints, nothing changes. YAML: `setpoints` key, see the README.

### Fixes

- No more "provides the deprecated temperature_unit / current_temperature" warning on recent Home Assistant versions: the native temperature properties are used when available.
- `input_select` sources can now be controlled. Before, changing the preset or HVAC mode did nothing.
- A temperature, humidity or power sensor that becomes unavailable no longer keeps its last value. For example, the thermostat no longer reports "heating" indefinitely after the power plug goes offline.
- A select in an unrecognized state shows as unknown instead of Comfort / heating.
- Temperature sensors in °F or K are converted to °C.
- Startup initialization is tied to the entity's lifetime, and an entity added while Home Assistant is starting is initialized right away.
