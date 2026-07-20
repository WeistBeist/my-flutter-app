# my-flutter-app

A Flutter application (Dart). Scaffolded with the standard Flutter starter (counter demo) in `lib/main.dart`.

## Cursor Cloud specific instructions

### Environment
- The Flutter SDK (stable, bundles Dart) is installed at `/opt/flutter` and is on `PATH` via `~/.bashrc` (`/opt/flutter/bin`). Verify with `flutter --version`.
- Web support is enabled and Chrome is available, so the web target is the easiest way to run/demo the app in this headless VM. Android and Linux-desktop toolchains are NOT installed (no Android SDK, no `ninja`/GTK), so `flutter run -d linux` and Android builds are not expected to work here.
- The update script runs `flutter pub get` to refresh Dart package dependencies.

### Common commands (run from repo root)
- Lint/static analysis: `flutter analyze`
- Tests: `flutter test`
- Run in dev mode (web): `flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0` (serves at `http://localhost:8080`). Alternatively `flutter run -d chrome`.

### Notes / gotchas
- The first web build is slow (compiling to JS/Wasm); expect ~30–60s before `lib/main.dart is being served at ...` appears. Subsequent hot reloads (`r` in the run session) are fast.
- `web-server` device does not auto-open a browser and has no in-browser debugger; open `http://localhost:8080` manually. Use `-d chrome` if you want the launcher to open Chrome for you.
