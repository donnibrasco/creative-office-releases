# Creativeprocess Office apps

Desktop and mobile apps for [Creativeprocess Office](https://office.creativeprocess.io).

## Download

| Platform | Download |
| --- | --- |
| Windows 10+ | [Windows installer (.exe)](https://office.creativeprocess.io/download/windows) |
| macOS (Intel & Apple silicon) | [macOS app (.dmg)](https://office.creativeprocess.io/download/mac) |
| Android 7+ | [Android app (.apk)](https://office.creativeprocess.io/download/android) |

Older versions and release notes are under [Releases](../../releases).

## First launch

The apps are not yet signed by a verified publisher, so your system asks you to confirm the first time:

- **Windows:** if SmartScreen appears, click **More info → Run anyway**.
- **macOS:** the easiest way is to paste this into **Terminal**. It downloads, installs and opens the app:

  ```bash
  curl -fsSL https://office.creativeprocess.io/install-mac.sh | bash
  ```

  If you use the `.dmg` and the app won't open (the Dock icon keeps bouncing, or macOS says it can't verify the app), open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
- **Android:** allow your browser or file manager to **install unknown apps** when prompted.

## Updates

- **Windows** updates itself in the background.
- **macOS** tells you when a new version is ready to download.
- **Android:** install the new `.apk` over the old one; your sign-in is kept.
