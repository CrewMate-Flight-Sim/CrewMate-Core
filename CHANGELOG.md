# Changelog

## 1.1.1

- Closing the sim is now noticed: `sim-in-flight` is emitted with `false` and `telemetry_data` stops, then `true` again once the next flight is loaded. Before, the last values kept coming and the app stayed connected. Apps should clear their stored telemetry on `false`, or the next flight is compared with the old values.
- `telemetry_data` waits until the sim has sent every variable. Before, the first message after a stream start could hold zeros. A variable that never arrives is logged and sent as 0 after 2 seconds.

## 1.1.0

- Added a hold-to-mute button: `set_mic_bindings` takes an optional `holdMute` binding, and `hold_mute_state` (`{ held }`) is emitted on press and release. Apps that don't send it behave as before.

## 1.0.0

- First release: the Rust backend of CrewMate A350 1.0.2, unchanged in behaviour, as a library. Apps provide a `Config`, register commands through `handler!` and call `install_panic_hook` from `main`.
