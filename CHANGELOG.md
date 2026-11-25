# Changelog

## 0.1.1

- The functions of the package are declared `@tier(app)`, which is what they are: they allocate (a `Uuid`, an event, a string of text) and the host and phone packages use
  `std` freely.  A function with no `@tier` is checked at the tier of the project that holds the package, so an embedded-tier project that held 0.1.0, as
  `orbit/noble-examples` does through `smp-client-nv`, failed its build with E4000 on functions it never calls.  No signature and no behaviour changed.

## 0.1.0

- `permissions`: the state of a permission (`Granted`, `Denied`, `DeniedForever`, `Undetermined`, `Unknown`) derived from whether it is granted,
  whether the app has asked and whether the system would explain; `request`, which asks and waits for the system's dialog to close;
  `should_explain` and `open_settings`; the `Backend` trait with the five calls of a platform.
- `android`: the backend of an app built with `novo mobile build`, over the runtime's `novo_android_permission_*` functions.
