# Demo app

The demo app exercises the Flutter Stellar SDK: key generation, Horizon queries, payments, trust lines, Soroban contract calls, and the smart account flows. Use it to try features interactively and as a reference for wiring the SDK into a Flutter application.

## Run

From this folder:

```bash
flutter pub get
flutter run
```

Pick a target with `flutter devices` and `flutter run -d <device>`, or use `flutter run -d chrome` for the web build.

## Structure

- `lib/` holds the app source and the screens for each feature area.
- `android/`, `ios/`, and `web/` hold the platform runners.

See the main [README](../README.md) for SDK installation and the [documentation](../documentation/) for guides.
