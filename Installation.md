# Installation

Download the build for your platform from the [Releases page](https://github.com/drlholloway/sightings/releases).

## macOS

1. Unzip `sightings-macos-<version>.zip` and drag `Sightings.app` to Applications.
2. The build is not yet notarized, so the first launch is refused. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** (older macOS: right‑click the app and choose **Open**). This is a one‑time step.
3. Plug in the DCA75. No driver is needed; the app connects automatically.

Works on Apple silicon and Intel Macs. `libusb` is bundled inside the app.

## Linux (x86‑64)

Three builds are on the Releases page. Whichever you pick, install the **udev rule** once so your user can open the unit without root. It goes on the host system, even for the Flatpak, which cannot install it for you. Paste this into a terminal; it writes the rule and reloads udev, with no file to download:

    echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="04d8", ATTR{idProduct}=="f8ca", MODE="0660", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/60-dca75.rules >/dev/null && sudo udevadm control --reload && sudo udevadm trigger

Then plug in (or replug) the unit. From 0.3.5 the same command is in the app under **Settings → Linux USB access** with a copy button, and in the "access denied" banner.

Prefer the file? `60-dca75.rules` is in the tarball, and from 0.3.5 it is also attached to every release. From the folder it is in:

    sudo cp 60-dca75.rules /etc/udev/rules.d/
    sudo udevadm control --reload && sudo udevadm trigger

Still "access denied" after replugging? See [Troubleshooting](Troubleshooting#linux-access-denied-or-permission-errors).

### AppImage (single file, from 0.3.3)

    chmod +x Sightings-<version>-x86_64.AppImage
    ./Sightings-<version>-x86_64.AppImage

Up to 0.3.5 the file was called `sightings-linux-x64-<version>.AppImage`.

`libusb` is bundled; GTK 3 comes from your distribution (installed on any desktop). From 0.3.4 the build targets GLib 2.72 or newer, so it runs on Ubuntu 22.04, Debian 12, Linux Mint 21, Pop!_OS 22.04 and anything later; 0.3.3 needed GLib 2.80. If it refuses to start with a FUSE error, install `libfuse2` (Ubuntu 22.04 and newer: `sudo apt install libfuse2`) or run it with `--appimage-extract-and-run`. Data lives in `~/.local/share/dev.laneholloway.workbench/`, the same place as the tarball build.

### Flatpak (from 0.3.1)

Brings its own GTK and libusb, so nothing else to install. (0.3.3's bundle was missing libusb and could not connect; fixed in 0.3.4.)

    flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
    flatpak install --user sightings-linux-x64-<version>.flatpak

Sightings then appears in your app menu, or run `flatpak run dev.laneholloway.Sightings`. The app has raw USB access (`--device=all`), which the DCA75 needs. Data lives under `~/.var/app/dev.laneholloway.Sightings/`.

### Tarball

1. Extract `sightings-linux-x64-<version>.tar.gz` anywhere, e.g. `~/Apps/sightings` (the udev rule is included in the archive too).
2. Run `./workbench`.

Needs GTK 3 with GLib 2.72 or newer and `libusb-1.0` from your distribution (Debian/Ubuntu: `sudo apt install libgtk-3-0 libusb-1.0-0`; Fedora: `sudo dnf install gtk3 libusb1`). Verified on Pop!_OS 24.04.

## Upgrading

Your data is kept on every platform. macOS: replace `Sightings.app` in Applications. Flatpak: `flatpak install --user` the new file, it updates in place. AppImage: from 0.3.6 the image carries update information, so [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) and compatible tools update it in place (it downloads only the changed parts, using the `.zsync` file published with each release); 0.3.5 and older have none, so download 0.3.6 once by hand. Tarball: extract over the old directory. Android: open the new APK; it installs over the existing app because releases are signed with the same key.

## Android

1. Download `sightings-android-<version>.apk` on the phone and open it. Allow installs from the browser when asked.
2. Connect the DCA75 with a **USB OTG** cable or adapter.
3. Android offers to open Sightings and asks for USB permission; accept it.

The phone powers the unit over OTG. If the unit's screen does not light, keep its AAA battery fitted or use a powered OTG hub. Only phones with USB host support can install the app.
