# Changelog

## 1.1.0

- Added a hold-to-mute button: `set_mic_bindings` takes an optional `holdMute` binding, and `hold_mute_state` (`{ held }`) is emitted on press and release. Apps that don't send it behave as before.

## 1.0.0

- First release: the Rust backend of CrewMate A350 1.0.2, unchanged in behaviour, as a library. Apps provide a `Config`, register commands through `handler!` and call `install_panic_hook` from `main`.
