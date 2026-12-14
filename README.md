![ArkNchill](./assets/arknchill.svg)

**A media center you can control from the couch.** Browse your local collection and add-on catalogs, pick a soundtrack in your language and translate subtitles with AI. Use a TV remote, gamepad, mouse or keyboard.

## Privacy and on-device translation

**Subtitle translation runs on your device.** Once the required models are installed, you can translate local subtitle files offline. ArkNchill does not send subtitle text to a cloud translation service. You do not need an API key or a translation subscription.

- **Windows, Linux and ArkNchill OS** run Argos or M2M100 translation models on the CPU using CTranslate2.
- **Android TV and Google TV** use Google ML Kit for on-device translation. The SDK downloads language packs as needed and [sends usage and performance metrics to Google](https://developers.google.com/ml-kit/terms).

**Local profiles** keep settings and playback history on the device. You can play local files and translate subtitles without creating an ArkNchill account.

**Network access** is used for model downloads and update checks. Online catalogs, streams and subtitle searches contact the relevant providers. Depending on the feature, those providers may receive search terms, title identifiers or requests for specific files.

## Downloads

Choose your device below. Each platform has its own update channel, so version numbers can differ. GitHub’s **Latest** badge applies to a single release.

| Platform | Download | Release notes |
| --- | --- | --- |
| Android TV or Google TV · Android 8 or later | [APK 1.1.9](https://github.com/MateuszArk/ArkNchill/releases/download/android-tv/ArkNchill-1.1.9-Android-TV.apk) | [Android TV updates](https://github.com/MateuszArk/ArkNchill/releases/tag/android-tv) |
| Windows x64 | [EXE 1.1.9](https://github.com/MateuszArk/ArkNchill/releases/download/windows-app/ArkNchill-1.1.9-Windows-x64.exe) | [Windows updates](https://github.com/MateuszArk/ArkNchill/releases/tag/windows-app) |
| Arch Linux or CachyOS · x86_64 · Python 3.14 | [TAR.GZ 1.2.0](https://github.com/MateuszArk/ArkNchill/releases/download/linux-app/ArkNchill-1.2.0-Linux-x86_64.tar.gz) | [Linux updates](https://github.com/MateuszArk/ArkNchill/releases/tag/linux-app) |
| ArkNchill OS · x86_64 UEFI | [ISO 0.8 and setup guide](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) | [OS app 1.2.1](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) |

**Already installed?** Open **Settings → Check for updates**. On ArkNchill OS this updates the app without reinstalling the system. If your installation predates separate update channels, install the current package for your platform once. The OS guide covers older OS installations.

## Installation

<details>
<summary><strong>Android TV and Google TV</strong></summary>

Transfer the APK to your TV using a USB drive. Open it in a file manager, allow that file manager to install unknown apps if prompted, then install ArkNchill. You can turn the permission off afterwards.

</details>

<details>
<summary><strong>Windows</strong></summary>

Run the downloaded EXE and follow the installer prompts. Launch ArkNchill from the Start menu.

</details>

<details>
<summary><strong>Arch Linux and CachyOS</strong></summary>

Open a terminal in the folder containing the downloaded archive and run these commands in order.

```bash
tar -xzf ArkNchill-1.2.0-Linux-x86_64.tar.gz
cd ArkNchill
bash install.sh
```

Run the installer as your regular desktop user. If dependencies are missing, the installer may offer to update the system and install packages through pacman. Review the proposed changes before confirming.

</details>

<details>
<summary><strong>ArkNchill OS for a dedicated media PC</strong></summary>

Follow the [USB setup guide](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) to assemble and verify the image. Try Live mode before installing. **Installation erases the selected drive.** After installation, check for app updates in Settings.

</details>

## Built-in browser and streaming services

On **Windows, Arch Linux, CachyOS and ArkNchill OS**, open **Streaming services** to use YouTube, Crunchyroll, Netflix, Prime Video or Disney+ through their official websites in the built-in Chromium browser. **Open Browser** starts a separate private session at Google. Each service controls sign-in and playback. Protected video may require Widevine and compatible codecs, and some services restrict playback in embedded browsers.

**On a handheld** such as a ROG Ally running Windows or Arch-based Linux, you can search for a title without switching to the desktop or tapping small controls. **On a TV**, you can leave the handheld in its dock and use a gamepad from the couch, even on websites designed for a mouse.

<details>
<summary><strong>Use a gamepad to search and play a video</strong></summary>

For example, open **YouTube** and use the **left stick** to scroll. If the D-pad skips the search field, press **LB** to enable the pointer, move it with the **right stick** and press **A** to click. Press **X** to open the on-screen keyboard. Use the **D-pad** to move between keys and **A** to select them. Press **X** again to close the keyboard.

These are Xbox button labels. On PlayStation controllers, use **L1**, **Cross** and **Square** for **LB**, **A** and **X** respectively.

</details>

<details>
<summary><strong>Sign in on a personal handheld or a shared TV</strong></summary>

**Personal handheld.** Select **Crunchyroll**, choose **Yes** when asked to keep the login session, then sign in on the official website. Reopen the same service tile under the same ArkNchill profile to reuse the session. The service may ask you to sign in again when the session expires.

**Shared TV.** Select a service, choose **No**, then sign in on its website. Exit the service when finished. This discards the private session but leaves any previously saved session on disk. To end a saved session, open it and sign out on the service’s website.

**Don’t ask again** saves your Yes or No preference for that service. Anyone who can open your ArkNchill profile may be able to use a saved session.

</details>

<details>
<summary><strong>How sign-in data is stored</strong></summary>

You enter your password directly on the provider’s website. ArkNchill stores cookies and site data to keep the session active. It does not save your password for autofill. Each ArkNchill profile has separate browser storage for each service.

Persistent browser data and cache are stored under these directories by default.

- **Windows** — `%LOCALAPPDATA%\ArkNchill\streaming`
- **Linux and ArkNchill OS** — `~/.local/share/arknchill/streaming` or `$XDG_DATA_HOME/arknchill/streaming` if configured

Treat these folders as private. Session cookies can grant access to an account.

</details>

## First playback

Open **Local Disk** to play your own files. To browse online, add a catalog and a compatible source you have permission to use. A catalog lists titles and artwork. It does not provide playback on its own.

<details>
<summary><strong>Connect an add-on from your computer, phone or USB drive</strong></summary>

ArkNchill supports add-ons for catalogs, subtitles, and playback sources. Each add-on has a manifest URL ending in `/manifest.json`. If an add-on requires configuration, choose your settings on its website first and copy the URL it generates.

### On Windows and Linux

1. Copy the full manifest URL to your clipboard.
2. Open **Add-ons → Add add-on** in ArkNchill. The app reads the URL from your clipboard and fetches the manifest.
3. Check that the add-on appears in the list.

### On Android TV

To paste a link from your phone, open **Add-ons → Send link from phone**. Scan the QR code, paste the manifest URL and confirm the domain on your TV. Use a trusted local network because the link is sent over HTTP. The code works once and expires after two minutes.

Open **Add-ons → Add manifest** to enter a URL, or import `manifestlink.txt` from a USB drive. The file should contain just one manifest URL.

**Streaming Catalogs** is available directly under **Add-ons → Add manifest** on TV. For USB import, save [manifestlink.txt](https://github.com/MateuszArk/ArkNchill/raw/refs/heads/main/examples/streaming-catalogs/manifestlink.txt) at the root of the drive. You can also [view the catalog QR code](./examples/streaming-catalogs/qr.svg).

Keep personal manifest URLs private. They can contain account credentials.

</details>

<details>
<summary><strong>Choose audio, subtitles and video quality</strong></summary>

In **Settings → Audio**, pick a language. **Off** skips track checks. **Search only** finds streams with matching audio. On desktop and ArkNchill OS, **Search and download** can also retrieve a separate track when available. Choose **Stop** to skip the search for this selection or **Search again** to retry.

When matching audio is selected, subtitles and automatic translation start disabled. You can enable subtitles in the player.

On TV, a 1080p preference cannot convert a fixed 4K stream. If playback stutters, choose a 1080p source directly.

</details>

<details>
<summary><strong>Control the player with a gamepad</strong></summary>

Press **Up** on the D-pad to focus the timeline, **Left / Right** to seek in five-second steps and **Down** to return to the buttons.

On Windows, Linux and ArkNchill OS, use **LB** to show or hide the controls. **RB** starts the next episode when the button appears. **X** opens subtitle sync on Xbox. Translation messages appear above the controls.

</details>

---

[Release notes](https://github.com/MateuszArk/ArkNchill/releases) · [Report a problem](https://github.com/MateuszArk/ArkNchill/issues)

This repository hosts downloads and documentation. Use the packages above to install ArkNchill. GitHub’s automatic source archives contain the repository files.
