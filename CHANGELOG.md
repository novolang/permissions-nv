# Changelog

## 0.1.0

- `permissions`: the state of a permission (`Granted`, `Denied`, `DeniedForever`, `Undetermined`, `Unknown`) derived from whether it is granted,
  whether the app has asked and whether the system would explain; `request`, which asks and waits for the system's dialog to close;
  `should_explain` and `open_settings`; the `Backend` trait with the five calls of a platform.
- `android`: the backend of an app built with `novo mobile build`, over the runtime's `novo_android_permission_*` functions.
