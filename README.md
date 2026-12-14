# ArkNchill

ArkNchill is a media center for Windows, Linux, Android TV and ArkNchill OS. Browse movies and series, play local videos, and translate subtitles with AI. Use a gamepad on your computer or a remote on your TV.

[Downloads](#downloads) · [ArkNchill OS](#arknchill-os) · [Android TV](#android-tv-and-google-tv) · [Windows](#windows) · [Linux](#linux) · [Add-ons](#how-to-add-add-ons) · [Audio setup](#audio-tracks-and-aiostreams)

## Downloads

Choose your platform below. Each app has its own update channel. GitHub’s **Latest** label stays on the [1.1.4 migration release](https://github.com/MateuszArk/ArkNchill/releases/tag/v1.1.4) for older Windows, Linux and Android TV installations.

| Platform | Download | Release notes |
| --- | --- | --- |
| Android TV or Google TV · Android 8 or later | [APK 1.1.9](https://github.com/MateuszArk/ArkNchill/releases/download/android-tv/ArkNchill-1.1.9-Android-TV.apk) | [Android TV updates](https://github.com/MateuszArk/ArkNchill/releases/tag/android-tv) |
| Windows x64 | [EXE 1.1.9](https://github.com/MateuszArk/ArkNchill/releases/download/windows-app/ArkNchill-1.1.9-Windows-x64.exe) | [Windows updates](https://github.com/MateuszArk/ArkNchill/releases/tag/windows-app) |
| Arch Linux or CachyOS · x86_64 · Python 3.14 | [TAR.GZ 1.2.0](https://github.com/MateuszArk/ArkNchill/releases/download/linux-app/ArkNchill-1.2.0-Linux-x86_64.tar.gz) | [Linux updates](https://github.com/MateuszArk/ArkNchill/releases/tag/linux-app) |
| ArkNchill OS · x86_64 UEFI PCs and handhelds | [ISO 0.8 and installation guide](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) | [OS app 1.2.1](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) |

[All releases](https://github.com/MateuszArk/ArkNchill/releases) · GitHub’s **Source code** archives contain repository documentation. Use the platform downloads above to install ArkNchill.

### ArkNchill OS

**Already installed?** Open **Settings → Check for updates**. The app verifies the package and restarts automatically without a password. The OS 0.8 image includes app 1.1.3. Updating to 1.2.1 adds display controls, WebP poster support, shared thumbnails and playback quality settings. You can keep your installation and USB drive as they are.

**First installation** · Follow the [ISO download and verification guide](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app). The download helper joins both parts and checks the full image. Write the complete ISO to a USB drive using Rufus in DD mode. Boot in UEFI mode and choose **1 — Live** to test your TV, dock and controls. Changes in Live mode are temporary.

> **Back up your data before installing.** Option 2 erases all partitions on the selected internal drive. The drive must be at least 24 GiB. Option 4 checks the installation media and eligible drives without writing to disk.

After updating, open **Settings → System → Displays** to choose **Single screen**, **Mirror** or **Extend**. For a docked handheld, select **Auto · External first** to use the TV when connected.

## Installation

With multiple profiles, ArkNchill opens the profile picker at startup on Windows, Linux and Android TV. On Windows and Linux, new profiles have no PIN by default. Select **Create PIN** and enter four digits to protect a new profile.

Choose **Streaming → Open Browser** to open Google inside ArkNchill. Use the controller to browse on Windows and Linux, or the D-pad on Android TV. Android TV requires a working Android System WebView for this feature.

**Android TV** · Use **Settings → Check for updates** or install the APK above over your existing app. The GitHub button opens this repository or displays a QR code on TVs without a browser.

**Windows, Linux and Android TV** · If you are on a version older than 1.1.4, use **Settings → Check for updates** once to install 1.1.4. You can also install the matching download above. Future checks use only your platform’s channel.

### Player controls

Press **D-pad Up** to select the timeline. Use **Left** and **Right** to seek in five-second steps. Press **Down** to return to the last control. Windows, Linux and ArkNchill OS show hints for connected gamepads. Android TV keeps the controls available without showing gamepad icons.

On Windows, Linux and ArkNchill OS, use **LB** to show or hide the controls. **RB** starts the next episode when the button appears. **X** opens subtitle sync on Xbox. Translation messages appear above the controls.

### Video quality

On Windows, Linux and ArkNchill OS, open **Settings → Performance**. Auto starts at 720p and can switch to 1080p when the source and rendering speed allow it. Select 720p, 1080p or 4K to set an output limit without resizing the interface. GPU acceleration is optional and off by default. Try 720p if playback stutters.

Windows 1.1.9, Linux 1.2.0 and OS app 1.2.1 use the same video display path with GPU acceleration on or off. If audio continues while the picture freezes, update the app first. If the problem persists, turn off GPU acceleration and reopen the film.

On Android TV, open **Settings → Performance** to set a preferred limit for adaptive tracks. Sources labelled above your limit appear later within each add-on and ask for confirmation. The player shows the video dimensions. If you see **3840×2160 ↑ 1080p**, the stream is still 4K. Choose a separate 1080p source to reduce bandwidth and decoding work.

### Android TV and Google TV

**Remote navigation** · In Settings, press Down from **Edit profile** to reach **Audio**, then Right for **Performance**. Press OK to open the selected option. In catalogs, Left and Right stay in one row. Up and Down keep your preferred column across rows of different lengths.

ArkNchill is currently unavailable on Google Play. You can install the APK from a USB drive without typing a download address with your remote.

1. On a computer, download the [Android TV 1.1.9 APK](https://github.com/MateuszArk/ArkNchill/releases/download/android-tv/ArkNchill-1.1.9-Android-TV.apk). Copy it to a USB drive without extracting it.
2. Connect the drive to your TV or streaming box. Open a file manager that supports USB storage. If you need one, install it from Google Play on your TV.
3. Browse to the USB drive and open the APK. If Android asks for permission, select **Settings** and enable **Allow from this source** only for the file manager you are using.
4. Go back, reopen the APK if necessary, and select **Install**. When installation finishes, select **Open**.
5. Turn off **Allow from this source** for the file manager. Look for **Install unknown apps** under **Apps → Special app access** or **Security & restrictions**. Menu names vary by device.

TVs running webOS or Tizen cannot install Android APKs directly. You can use an Android TV or Google TV streaming device connected to the TV.

### Windows

Download the EXE, open it, and follow the installer prompts.

### Linux

**KDE menu fix in Linux 1.1.5** · If the menu still opens an older copy after updating to 1.1.4, close ArkNchill and run `kbuildsycoca6 --noincremental` in Konsole. Reopen ArkNchill from the menu and choose **Settings → Check for updates** to install the latest Linux version. Future updates keep the same launch path.

On CachyOS or Arch Linux, open a terminal in the folder containing the downloaded archive and run these commands in order.

```bash
tar -xzf ArkNchill-1.2.0-Linux-x86_64.tar.gz
cd ArkNchill
bash install.sh
```

Run the installer as your regular desktop user. If dependencies are missing, the installer may offer to update the system and install packages through pacman. Review the proposed changes before confirming.

## Audio tracks and AIOStreams

**Android TV and Google TV**

Open **Settings → Audio** and select a language. The default is **Off**. ArkNchill checks available audio tracks in the background and lists matching sources above **All sources**. Some providers block track inspection or omit language labels. The regular list stays available even if no matches are reported. Use **Stop** beside the progress counter or **Search again** to repeat the checks. Android TV searches tracks included in the streams. Choose **Search only** or **Off**. Off keeps your language for next time. When the selected audio track matches, subtitles start off and AI translation does not run automatically. You can still enable subtitles in the player.

The player prefers the selected language when the stream includes it. Open the **speaker** button during playback to check the actual supported tracks and switch between them. Unlabelled sources can still contain the language you want.

**Windows 1.1.9, CachyOS / Arch Linux 1.2.0 and ArkNchill OS app 1.2.1**  
The steps below cover both desktop platforms. Downloading audio from another stream and using a local audio file are desktop features.

Choose **Settings → Audio**. The default is **None**, which leaves the regular source list unchanged. Pick a language to see sources with matching audio above **All sources**. ArkNchill checks the audio tracks inside each stream. A subtitle, a flag in the filename or a label such as `MULTI` or `CEE` alone cannot confirm a match. A language match can be a dub or a voice-over.

### 1. Set up the main manifest for video and audio

Already playing movies through AIOStreams? Keep your current manifest and go to step 2 if you want to search more sources.

1. Open the [AIOStreams configurator](https://aiostreams.elfhosted.com/stremio/configure) and select **Start setup**.
2. In **Services**, connect a supported service you use. Enter its credentials only on a trusted instance. In **Addons → Marketplace**, enable the add-ons that provide your playback sources.
3. In **Filters**, choose the video quality and size you normally want. Under **Language**, prefer your audio language. Avoid making it required if some releases lack language labels.
4. In **Save & Install**, set a unique password and choose **Create**. Save the UUID and password privately. Choose **Copy install link**.
5. On either desktop platform, open **ArkNchill → Settings → Configure manifest URL → Paste from clipboard → Save and verify**. This link supplies your normal list of video sources.

### 2. Optional — search more sources for audio

If the main list has no match, a second AIOStreams configuration can search other releases without changing the list you use to choose video.

1. Open the [configurator](https://aiostreams.elfhosted.com/stremio/configure) in a private window. Start a **new** setup so your main configuration stays intact. Connect your service again and choose additional compatible source add-ons where available.
2. Under **Filters**, allow more resolutions, qualities and file sizes. Raise or clear **Result Limits** where available. Prefer the desired language and allow unlabelled results. For example, a 1080p release could provide the Polish track for your 4K video.
3. Use **Save & Install → Create → Copy install link** again. Keep the second UUID and password. In ArkNchill, open **Settings → Configure manifest URL → Additional audio sources → Paste from clipboard**. Leave the main URL in place.
4. Try the same title again. A second link with identical sources and filters may return only duplicates. Availability depends on the services and the release. See the [AIOStreams setup guide](https://docs.elfhosted.com/stremio-addons/guide/aiostreams-setup/) for hosting limits.

### Playing a track

- In **Settings → Audio**, choose **Search only** to highlight matches without downloading audio. Choose **Search and download** to look for compatible audio online. **Off** stops automatic audio search, selection and downloads while keeping your language preference.
- When the active audio track matches your preference, playback starts without subtitles or automatic AI translation. This also applies to downloaded audio you select. You can still enable subtitles manually. If there is no match or audio mode is off, your usual subtitle settings apply.
- Select **Stop** beside the progress counter to skip the search and automatic download for this list. Pick any source immediately. **Search again** restores your preferred mode. When a search has finished, **Skip download** lets you bypass automatic downloads.
- With **Search and download** enabled, select a video source. If it already contains your language, no download is needed. Otherwise ArkNchill checks the other regular sources first and then the additional manifests for the same movie or episode.
- Automatic matching checks the language and allows up to two seconds of difference in running time. Different cuts can still drift out of sync. Downloading one track may transfer as much data as the full video.
- When the check finishes, select **Use downloaded audio** to start with that track, then **Play**. Leave it unchecked to keep the video's own audio. You can still play if the search fails.
- During playback, open **Audio track** to switch to **Downloaded audio**, choose **Find audio** for a manual search, or **Add audio from file** for a local track. Adjust the audio delay if needed. The app remembers the timing for the matched track.
- Downloaded tracks share a **2 GB** cache. ArkNchill removes the oldest eligible files when it needs space. Keep personal manifest links and keys out of screenshots and public issues.

## How to add add-ons

ArkNchill supports add-ons for catalogs, subtitles, and playback sources. Each add-on has a manifest URL ending in `/manifest.json`. If an add-on requires configuration, choose your settings on its website first and copy the URL it generates.

### On Windows and Linux

1. Copy the full manifest URL to your clipboard.
2. Open **Add-ons → Add add-on** in ArkNchill. The app reads the URL from your clipboard and fetches the manifest.
3. Check that the add-on appears in the list.

### On Android TV

To paste a link from your phone, open **Add-ons → Send link from phone**. Scan the QR code, paste the manifest URL and confirm the domain on your TV. Use a trusted local network because the link is sent over HTTP. The code works once and expires after two minutes.

Open **Add-ons → Add manifest** to enter a URL, or import `manifestlink.txt` from a USB drive. The file should contain just one manifest URL.

### Streaming Catalogs

Browse movies and series from Netflix, HBO Max, Disney+ and other services. This third-party add-on provides catalogs only.

**Windows and Linux** · Open **Add-ons → Info**, choose **Streaming Catalogs · copy address**, then go back and select **Add add-on**. You can also copy the URL below.

```text
https://7a82163c306e-stremio-netflix-catalog-addon.baby-beamup.club/manifest.json
```

**Android TV** · Open **Add-ons → Add manifest · Streaming Catalogs** to install it directly with your remote. If it is already installed, you will find it under **Installed**.

For USB installation, [download manifestlink.txt](https://github.com/MateuszArk/ArkNchill/raw/refs/heads/main/examples/streaming-catalogs/manifestlink.txt)

1. Save the file as `manifestlink.txt` in the top-level folder of a USB drive.
2. Connect the drive to your TV and select **Add-ons → Add manifest from TXT file**.

<details>
<summary>Show QR code for mobile download</summary>

Scan the code and select **Download raw file** on GitHub.

<img src="./examples/streaming-catalogs/qr.svg" width="196" height="196" alt="Streaming Catalogs file for Android TV">

</details>

### More example manifests

| Add-on | Provides | URL to copy |
| --- | --- | --- |
| Cinemeta | Movies and series | `https://v3-cinemeta.strem.io/manifest.json` |
| Anime Kitsu | Anime | `https://anime-kitsu.strem.fun/manifest.json` |
| OpenSubtitles v3 | Subtitles | `https://opensubtitles-v3.strem.io/manifest.json` |

**Seeing posters but no playback options?** Catalogs provide artwork and descriptions. To watch a title, you also need a playback source for it. Only access content you have permission to watch.

**Keep personal links private.** A configured manifest URL may contain an API key or account token. Keep it out of public issues and screenshots. Delete the text file from the USB drive after importing it.
