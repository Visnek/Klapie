<p align="center">
  <img src="assets/klapie-icon.png" width="128" height="128" alt="Klapie icon">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/klapie-wordmark-light.svg">
    <img src="assets/klapie-wordmark.svg" width="260" alt="klapie.">
  </picture>
</p>

<p align="center"><b>Get the day's footage in and synced – fast.</b><br>
Offload, sort, sync and recover footage for DaVinci Resolve and Adobe Premiere Pro.</p>

---

## Download

Get the latest version under **[Releases](https://github.com/Visnek/Klapie/releases/latest)**:

- **Mac:** `Klapie-<version>-Mac.zip` – unzip it and drag Klapie into Applications.
- **Windows:** `Klapie-<version>-Setup.exe` – run the installer.

### First launch: "Klapie can't be opened" / "Windows protected your PC"

Klapie is a small independent app, so it is not signed with a paid Apple or Microsoft certificate yet. Your computer shows a warning the first time. Klapie is safe: you only have to allow it once.

#### Mac
1. Unzip the download and drag **Klapie** into **Applications**.
2. Double-click Klapie. When macOS says it can't be opened, click **Done**.
3. Open **System Settings › Privacy & Security**, scroll down, and click **Open Anyway** next to Klapie. Enter your password.
4. Click **Open**. You won't be asked again.

On macOS 14 and older you can instead right-click Klapie › **Open** › **Open**.

If macOS says Klapie is "damaged", open Terminal and run:

    xattr -dr com.apple.quarantine /Applications/Klapie.app

#### Windows
1. If your browser blocks the download, click the three dots next to the file and choose **Keep**.
2. Run **Klapie-Setup.exe**.
3. When you see "Windows protected your PC", click **More info › Run anyway**.
4. Click **Yes** when Windows asks about administrator access. Klapie needs it to read cards and drives directly.

## What Klapie does

- **Offload** – copies cards and SSDs into your project and verifies every file.
- **Sort** – organizes footage by day and camera using each camera's own metadata, and warns you if a recording is missing.
- **Sync** – syncs cameras and audio by timecode and waveform, and can split the day into separate videos.
- **Import** – sends the synced day to DaVinci Resolve or Premiere Pro, with optional multicam.
- **Recover & repair** – finds deleted files on cards and drives, and repairs broken recordings.

## License

Klapie requires a license key. Contact tobias@visnekproduction.dk.

© 2026 Tobias Visnek · Visnek Production. All rights reserved.
