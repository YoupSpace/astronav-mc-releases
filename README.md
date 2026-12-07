<div align="center">

<img src="assets/logo.svg" width="96" alt="AstroNav Mission Control logo">

# AstroNav Mission Control

Configure, import, and replay your AstroNav Nano flights.

<img src="assets/flags/gb.svg" height="11" alt=""> <b>English</b> &nbsp;|&nbsp; <img src="assets/flags/nl.svg" height="11" alt=""> <a href="README.nl.md">Nederlands</a>

<br>

<a href="https://github.com/YoupSpace/astronav-mc-releases/releases/latest"><img src="assets/download.svg" height="60" alt="Download for Windows and Linux"></a>

<a href="https://github.com/YoupSpace/astronav-mc-releases/releases/latest"><img src="https://img.shields.io/github/v/release/YoupSpace/astronav-mc-releases?style=flat&labelColor=071018&color=1b8f83&logo=github&label=Release" alt="Release"></a>
<a href="https://github.com/YoupSpace/astronav-mc-releases/releases"><img src="https://img.shields.io/github/downloads/YoupSpace/astronav-mc-releases/total?style=flat&labelColor=071018&color=1b8f83&label=Downloads" alt="Downloads"></a>
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1b8f83?style=flat&labelColor=071018" alt="Windows 10 and 11">
<img src="https://img.shields.io/badge/Linux-x86__64-1b8f83?style=flat&labelColor=071018" alt="Linux x86_64">

</div>

<p align="center">
  <img src="assets/screenshots/overview.png" alt="Vehicle overview in AstroNav Mission Control">
</p>

AstroNav Mission Control (AstroNav MC) is the official desktop application for Windows and Linux for the **AstroNav Nano** flight controller by [YoupSpace](https://youpspace.com). Use it to configure your Nano, import its flight logs, and replay your missions, all offline.

## Features

- **Automatic detection.** Finds your AstroNav Nano over USB, also when more than one is connected, and shows its identity, health, and last flight.
- **Safe configuration.** Edit flight-estimation, launch-detection, recovery and status LED settings with validation, a local recovery copy, and read-back verification. Show everything in metric or imperial units.
- **Mission replay.** Replay flights with synchronized charts for altitude, velocity, acceleration, roll/pitch, temperature, and pressure, plus a 3D view of the rocket's attitude.
- **Firmware updates.** Install new AstroNav Nano firmware from the app. It is downloaded and verified before your Nano is touched.
- **Video overlay.** Put your telemetry on top of your launch video and export it as an MP4.
- **Offline archive.** Import flight logs into a local library that stays available without a device, and export them as CSV.
- **Private by design.** Your flights and settings stay on your computer. The app only contacts GitHub, to check for app and firmware updates.

AstroNav MC works with an AstroNav Nano in USB storage mode. It is a file-based tool. It does not provide live telemetry. The only serial command it sends is the restart into the bootloader during a firmware update.

## Quick start

1. **Install.** Download AstroNav MC from the [latest release](https://github.com/YoupSpace/astronav-mc-releases/releases/latest).
   - **Windows:** run the installer (`*-setup.exe`). No administrator rights are needed.
   - **Linux:** download the `*.AppImage`, make it executable (`chmod +x`), and start it. The AppImage updates itself. On Debian or Ubuntu you can also install the `*.deb` package, and on Fedora or openSUSE the `*.rpm` package.
2. **Connect.** Power your AstroNav Nano over USB and put it in USB storage mode. AstroNav MC finds it automatically.
3. **Fly and replay.** Configure your Nano under **Settings**, then open or import your flight logs under **Flights** to replay the mission.

The [AstroNav MC software manual](https://wiki.youpspace.com/software/astronav-mc/) explains every screen in detail.

> [!WARNING]
> The AstroNav Nano can control ignition and deployment hardware. Read the [safety documentation](https://wiki.youpspace.com/) before you connect a battery, E-match, or other pyro hardware. Keep **Fire apogee pyro** disabled unless your recovery system is connected and configured for that output.

## About YoupSpace

[YoupSpace](https://youpspace.com) is Youp's space for projects, products, and more. YoupSpace builds and sells hardware kits, such as the AstroNav flight controller kit, and shares the build process online. The motto: *anything is possible, you decide your limits.*

AstroNav started as a model rocketry project to build a rocket that flies 200+ meters. It grew into the **[AstroNav Nano](https://youpspace.com/astronav-nano/)**: a compact flight controller and flight-data logger for model rockets and similar vehicles. The Nano measures motion and environment, detects flight phases, logs the mission, and can trigger apogee deployment when enabled and configured.

## More information

<details>
<summary><b>System requirements</b></summary>

- **Windows:** Windows 10 or 11 (64-bit), with Microsoft Edge WebView2 (included in current Windows versions)
- **Linux:** a 64-bit (x86_64) distribution from 2022 or newer, such as Ubuntu 22.04, Debian 12, or Fedora 36, with WebKitGTK 4.1. To run the AppImage on Ubuntu 24.04 or newer, install `libfuse2t64` first.
- An AstroNav Nano with a USB cable, to configure the device or read new logs. Imported flights work without a device.
- For the video overlay export: FFmpeg. On Windows, install it with `winget install Gyan.FFmpeg`; on Linux, install the `ffmpeg` package.

</details>

<details>
<summary><b>Updates</b></summary>

AstroNav MC checks this repository for new versions and shows a banner when an update is available. Updates are signed and verified before installation. The Windows installer and the Linux AppImage update themselves. If you installed the `.deb` or `.rpm` package, download the new package from the latest release and install it over the old one. You can turn off automatic update checks under **Settings → Application**.

</details>

<details>
<summary><b>Privacy</b></summary>

AstroNav MC only contacts GitHub, for two things: to check this repository for app updates (you can turn this off under **Settings → Application**), and, while a Nano is connected, to check for new AstroNav Nano firmware. Firmware is only downloaded after you confirm. Your flight logs, settings, and recovery copies are stored only on your computer.

Discord activity is off by default. If you turn it on, the app talks only to the Discord app on your computer. Discord then shows the AstroNav logo, which it loads from GitHub, and a link to this page.

</details>

<details>
<summary><b>FAQ</b></summary>

**My Nano is not detected.**
Make sure the Nano is in USB storage mode and that your computer has mounted it. On Linux, open the drive once in your file manager if your desktop does not mount USB drives automatically. Check the [troubleshooting guide](https://wiki.youpspace.com/) for more steps.

**Can I use AstroNav MC without a Nano?**
Yes. Flights that you imported before stay available in the local library.

**Does AstroNav MC show live telemetry?**
No. AstroNav MC works with the files that the Nano stores in USB storage mode.

**Can I share the installer with a friend?**
Share the link to this page instead. The license does not allow redistribution of the installer.

</details>

## Support

Read the [troubleshooting guide](https://wiki.youpspace.com/) first. To report a security problem, follow the [security policy](SECURITY.md). For other questions, email [youpspace@outlook.com](mailto:youpspace@outlook.com) or use the [support page](https://youpspace.com/support/).

## License

AstroNav Mission Control is free to use, but it is **closed-source, proprietary software**. You may not redistribute, modify, or reverse engineer it. See [LICENSE](LICENSE). Open-source components and their licenses are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

<br>

<div align="center">

[Website](https://youpspace.com) · [Wiki](https://wiki.youpspace.com/) · [Manual](https://wiki.youpspace.com/software/astronav-mc/) · [AstroNav Nano](https://youpspace.com/astronav-nano/) · [Shop](https://youpspace.com/shop/) · [Contact](https://youpspace.com/contact/)

Copyright © 2026 [YoupSpace](https://youpspace.com). All rights reserved.

</div>
