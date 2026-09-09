# Building from source

Source: https://github.com/drlholloway/sightings, licensed under PolyForm Shield 1.0.0 (use, build, modify and share freely; do not build a competing product).

Requirements: Flutter stable (3.47 or newer); for desktop `libusb-1.0` (`brew install libusb` / `apt install libusb-1.0-0-dev`); for Android the SDK (platform 36) and JDK 17 or newer. The Android build uses Android Gradle Plugin 9.4 with Gradle 9.7 and built‑in Kotlin, so plugins that still apply the old Kotlin Gradle plugin will not compile; check a plugin's changelog for "built‑in Kotlin" before adding it.

    git clone https://github.com/drlholloway/sightings.git
    cd sightings
    dart pub get
    cd apps/workbench && flutter run -d macos      # or -d linux / -d android

Tests: `just test` runs every package's tests plus the widget tests (or run `dart test` in each package under `packages/` and `flutter test` in `apps/workbench`).

Layout: `packages/dca75_protocol` (frames, decoders, no I/O), `packages/dca75_transport` (libusb over dart:ffi, fakes, captures), `packages/dca75_device` (client, controller, sweeps, DCA55 and leakage measurements), `packages/dca75_store` (SQLite via drift), `apps/workbench` (the Flutter app, with the Android USB bridge in Kotlin), `tools/dca75_cli` (probe / identify / bench / replay from a terminal).

Releases: bump `version:` in `apps/workbench/pubspec.yaml`, add a release entry to the Flatpak metainfo, move the changelog's section under the new version, commit, push a `vX.Y.Z` tag; GitHub Actions builds the macOS zip (libusb bundled, ad‑hoc signed with entitlements preserved), Linux tarball, Flatpak bundle and signed Android APK and attaches them to a Release with the changelog section as the notes.

Dependencies: Dependabot opens weekly PRs for pub, Gradle and GitHub Actions. PRs that touch workflow files cannot be merged with a `gh` token lacking the `workflow` scope; apply the bump on `main` and close the PR instead.
