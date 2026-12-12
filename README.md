# ArkNchill

ArkNchill is a media center for Windows, Linux, and Android TV. Browse movies and series, play local videos, and translate subtitles with AI. Use a gamepad on your computer or a remote on your TV.

[Downloads](#downloads) · [Android TV](#android-tv-and-google-tv) · [Windows](#windows) · [Linux](#linux) · [Add-ons](#how-to-add-add-ons)

## Downloads

**Version 1.0.2** · [All releases](https://github.com/MateuszArk/ArkNchill/releases)

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-0078D4?style=for-the-badge)](https://github.com/MateuszArk/ArkNchill/releases/download/v1.0.2/ArkNchill-1.0.2-Windows-x64.exe) [![Download for Linux](https://img.shields.io/badge/Download_for_Linux-7547C8?style=for-the-badge)](https://github.com/MateuszArk/ArkNchill/releases/download/v1.0.2/ArkNchill-1.0.2-Linux-x86_64.tar.gz) [![Download for Android TV](https://img.shields.io/badge/Download_for_Android_TV-137D59?style=for-the-badge)](https://github.com/MateuszArk/ArkNchill/releases/download/v1.0.2/ArkNchill-1.0.2-Android-TV.apk)

| Platform | File |
| --- | --- |
| Android TV or Google TV running Android 8.0 or later | `ArkNchill-1.0.2-Android-TV.apk` |
| Windows 64-bit | `ArkNchill-1.0.2-Windows-x64.exe` |
| Linux x86_64 (CachyOS / Arch Linux, Python 3.14) | `ArkNchill-1.0.2-Linux-x86_64.tar.gz` |

GitHub automatically generates **Source code** archives from this documentation repository. For the app itself, use one of the three files above.

## Installation

### Android TV and Google TV

ArkNchill is currently unavailable on Google Play. You can install the APK from a USB drive without typing a download address with your remote.

1. On a computer, download the APK from this repository's Releases page. Copy it to a USB drive without extracting it.
2. Connect the drive to your TV or streaming box. Open a file manager that supports USB storage. If you need one, install it from Google Play on your TV.
3. Browse to the USB drive and open the APK. If Android asks for permission, select **Settings** and enable **Allow from this source** only for the file manager you are using.
4. Go back, reopen the APK if necessary, and select **Install**. When installation finishes, select **Open**.
5. Turn off **Allow from this source** for the file manager. Look for **Install unknown apps** under **Apps → Special app access** or **Security & restrictions**. Menu names vary by device.

TVs running webOS or Tizen cannot install Android APKs directly. You can use an Android TV or Google TV streaming device connected to the TV.

### Windows

Download the EXE, open it, and follow the installer prompts.

### Linux

On CachyOS or Arch Linux, open a terminal in the folder containing the downloaded archive and run these commands in order.

```bash
tar -xzf ArkNchill-1.0.2-Linux-x86_64.tar.gz
cd ArkNchill
bash install.sh
```

Run the installer as your regular desktop user. If dependencies are missing, the installer may offer to update the system and install packages through pacman. Review the proposed changes before confirming.

## How to add add-ons

ArkNchill supports add-ons for catalogs, subtitles, and playback sources. Each add-on has a manifest URL ending in `/manifest.json`. If an add-on requires configuration, choose your settings on its website first and copy the URL it generates.

### On Windows and Linux

1. Copy the full manifest URL to your clipboard.
2. Open **Add-ons → Add add-on** in ArkNchill. The app reads the URL from your clipboard and fetches the manifest.
3. Check that the add-on appears in the list.

### On Android TV

Open **Add-ons → Add manifest** and enter the full URL. For long addresses, you can import a text file instead.

1. On your computer, create a plain text file named `manifestlink.txt`. Paste a single manifest URL into it without quotes or extra text.
2. Save the file to a USB drive and connect it to your TV.
3. Open **Add-ons → Add manifest from TXT file** and select the file on the drive.

### Streaming Catalogs for Android TV

[Download manifestlink.txt](https://github.com/MateuszArk/ArkNchill/raw/refs/heads/main/examples/streaming-catalogs/manifestlink.txt) or scan the QR code below and choose **Download raw file** on GitHub.

<img src="examples/streaming-catalogs/qr.svg" width="212" height="212" alt="Open the Streaming Catalogs TXT file on GitHub">

Copy `manifestlink.txt` to the root of a USB drive. Connect it to your TV and select **Add-ons → Add manifest from TXT file**. Keep the filename unchanged.

This third-party add-on lists films and series from Netflix, HBO Max, Disney+ and other services. It does not provide playback or a subscription.

### Example manifests

| Add-on | Provides | URL to copy |
| --- | --- | --- |
| Cinemeta | Movie and TV catalogs | `https://v3-cinemeta.strem.io/manifest.json` |
| Streaming Catalogs | Streaming service catalogs | [Manifest](https://7a82163c306e-stremio-netflix-catalog-addon.baby-beamup.club/manifest.json) · [TV file](https://github.com/MateuszArk/ArkNchill/blob/main/examples/streaming-catalogs/manifestlink.txt) |
| Anime Kitsu | Anime catalog | `https://anime-kitsu.strem.fun/manifest.json` |
| OpenSubtitles v3 | Subtitles | `https://opensubtitles-v3.strem.io/manifest.json` |

**Seeing posters but no playback options?** Catalogs provide artwork and descriptions. To watch a title, you also need a playback source for it. Only access content you have permission to watch.

**Keep personal links private.** A configured manifest URL may contain an API key or account token. Keep it out of public issues and screenshots. Delete the text file from the USB drive after importing it.
