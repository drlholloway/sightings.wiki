# Sightings — DCA75 Workbench

Sightings is a free companion app for the **Peak Atlas DCA75 (DCA Pro)** semiconductor analyzer. It connects over USB, runs identify tests and curve sweeps, and keeps every reading in a local database so parts can be compared, binned and matched.

**Platforms:** macOS, Linux (x86‑64: AppImage, Flatpak or tarball), Android (phones and tablets with USB host).

![The Identify tab: a saved 2N5088 reading with its pinout, parameters and where it falls in its bin](images/identify-reading.png)

*Screenshots on this wiki come from the built‑in demo device, so the numbers are simulated; the layout is the real thing.*

## Start here

1. [Installation](Installation) — macOS, Linux, Android
2. [First steps](First-Steps) — connect, identify, drafts, tagging
3. [Curves](Curves) — the five sweeps and the leakage sweep
4. [DCA55‑equivalent and leakage measurements](Extra-Measurements)
5. [Parts, bins and matching](Parts-and-Bins)
6. [Pedal Builder](Pedal-Builder) — which circuits and positions a part is valid for
7. [Troubleshooting](Troubleshooting)
8. [Data, backup and export](Data-and-Backup)
9. [Building from source](Building-from-Source)

## No DCA75 yet?

Turn on **Demo device** in Settings to try everything against a simulated unit built from real measurements. See [First steps](First-Steps#no-unit-yet-demo-device).

## Downloads

Ready‑made builds are on the [Releases page](https://github.com/drlholloway/sightings/releases). Current release: **0.3.6** (2026‑09‑28). Every release's notes are also collected in the [changelog](https://github.com/drlholloway/sightings/blob/main/CHANGELOG.md).

**0.3.6** renames the AppImage to `Sightings-<version>-x86_64.AppImage` and gives it update information, so AppImageUpdate can keep it current. **0.3.5** made the Linux udev rule easier to install: the app shows a one‑line install command with a copy button, the rules file is attached to every release, and there are [troubleshooting steps](Troubleshooting#linux-access-denied-or-permission-errors) for “access denied”. **0.3.4** fixed the Linux builds: the AppImage and tarball now run on GLib 2.72+ distributions (Ubuntu 22.04 and later) and the Flatpak really bundles libusb; it also runs the DCA55 and leakage follow‑ups one after the other instead of colliding. **0.3.3** added outlier warnings to bin statistics and the AppImage build. **0.3.2** was a maintenance release: all dependencies and build actions brought current via Dependabot, including an upstream file‑picker fix for a path‑traversal bug in Android content‑provider paths (used by Restore), and a fix for macOS builds that had lost their entitlements, which stopped the Backup and Restore dialogs from opening. Upgrade if Backup or Restore did nothing on macOS.

## Support the project

Sightings is free. If you find it helpful, consider [buying me a coffee](https://buymeacoffee.com/drlholloway).

## Safety

Sightings never writes to the unit's firmware, calibration or serial number; those commands cannot even be constructed in its protocol library. Every error path returns the unit to its leads‑safe state.

*Not affiliated with Peak Electronic Design Ltd. Peak Atlas, DCA Pro and DCA75 are their trademarks.*
