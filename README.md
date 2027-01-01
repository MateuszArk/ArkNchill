![ArkNchill](./assets/arknchill.svg)

**A media center you can control from the couch.** Browse local files, the built-in ArkNchill Catalog and optional add-on catalogs, pick a soundtrack in your language and translate subtitles with AI. Use a TV remote, gamepad, mouse or keyboard.

[Downloads](#downloads) · [ArkNchill Catalog](#arknchill-catalog) · [Screenshots](#screenshots) · [ArkNchill OS](#arknchill-os) · [Browser](#built-in-browser-and-streaming-services) · [Audio](#audio-matching) · [FAQ](#faq)

## ArkNchill Catalog

**Built into ArkNchill on all four platforms since 1.5.0.** Open **Library** to browse trending movies and series, search for a title or explore its seasons and episodes. ArkNchill builds these views using public data from [Trakt](https://trakt.tv/). You can use them without a Trakt account, an API key of your own or an extra add-on.

### Make the Library yours

On desktop and ArkNchill OS, open **Add-ons → Edit · ArkNchill**. On Android TV, open **Add-ons → ArkNchill Catalog** to see your categories.

1. Choose **Create category**. Pick Anime or Animation, or choose another genre. Give the row a name and select movies, series or both.
2. Narrow the results by year range and minimum rating. Choose trending or popular titles, then save.
3. Move the row into place. For example, put Anime between trending movies and trending series. Use the reorder arrows on desktop or select a position with your TV remote.

Each local profile keeps its own rows and order. You can edit, hide or delete custom rows. Reordering add-on providers is a separate setting.

### Find a place to watch

- **Filter results** by genre, year or rating and hide watched titles. Keep browsing to load more. ArkNchill Catalog results appear first, followed by additional matches from compatible add-ons.
- **Choose your services** in the catalog settings. You can limit direct links to your selections and still search the full list of services.
- **Search in another language** using the original title or a translation listed by Trakt. For example, try *Game of Thrones*, *Gra o tron*, *Игра престолов* or *Juego de tronos* without changing your profile country.
- **Choose a country** when you create a profile. After an update, existing profiles without a country get a prompt after any PIN check. You can decide later or change it in **Edit profile**. Your interface language does not set your country.
- **Check regional offers** using the TMDB link on supported titles. It opens the title’s watch page for the selected country in the built-in browser.
- **Open a title** directly when [Wikidata](https://www.wikidata.org/) or [AniList](https://anilist.co/) provides a matching service link or identifier. Otherwise, use the service search menu for Disney+, HBO Max, Netflix, Prime Video, Apple TV, Crunchyroll or YouTube. Compatible add-ons can supply other playback sources.

A direct link identifies a title. Availability depends on your country and subscription. The service handles sign-in and may restrict playback in embedded browsers.

ArkNchill uses Trakt but is not endorsed or certified by Trakt.

## Catalog privacy

ArkNchill requests public title data and images from Trakt. These requests may include search terms, title identifiers, filters and a language for descriptions. ArkNchill does not sign you in to Trakt or sync your profile, PIN, personal lists or viewing history with Trakt. Requests for individual titles can reveal your interests.

Compatible search add-ons receive your search terms. Automatic service lookup sends an IMDb or TMDB identifier to Wikidata. For anime, ArkNchill can also request official links from AniList using the anime ID. You can turn it off in **Add-ons → ArkNchill Catalog**. Choosing regional offers opens TMDB with the title identifier and your selected country. Opening a service may send it a title identifier or search query. Like other websites, these providers receive your IP address and apply their own privacy policies. See [Trakt](https://trakt.tv/privacy), [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy) and [TMDB](https://www.themoviedb.org/privacy-policy).

Profile settings are stored on your device. You can change your country in **Edit profile** or delete the profile from **Settings → Profiles**. For questions about the app, [open an issue](https://github.com/MateuszArk/ArkNchill/issues) without including credentials, private links or personal data.

## Privacy and on-device translation

**Subtitle translation runs on your device.** Once the required models are installed, you can translate local subtitle files offline. ArkNchill does not send subtitle text to a cloud translation service. You do not need an API key or a translation subscription.

- **Windows, Linux and ArkNchill OS** run Argos or M2M100 translation models on the CPU using CTranslate2.
- **Android TV and Google TV** use Google ML Kit for on-device translation. The SDK downloads language packs as needed and [sends usage and performance metrics to Google](https://developers.google.com/ml-kit/terms).

On Windows, Linux and ArkNchill OS, open **Settings → AI translation** to set **Translation mode** for Argos and M2M100 separately. **Fast** is the default and translates each subtitle on its own. **Contextual** tries pairs of adjacent cues. **Extended** considers up to four cues and falls back to shorter groups if it cannot reliably align the result. Starting with 1.6.7, Extended also reviews the translated track before playback starts. Fast and Contextual can begin playback sooner. The original timing stays intact. If the combined text cannot be split reliably, the app keeps the separate translations.

On Android TV, open **Settings → Playback → AI-translated subtitles → Translation mode**. **Fast** translates lines separately. **Contextual** can join fragments of one sentence across two subtitles. **Extended** uses speaker labels and checks difficult lines again within a fixed budget. Android devices flagged as low on memory default to Fast. Others default to Contextual. All three modes use ML Kit and store the selection per profile.

The source language and available speaker labels affect how well ArkNchill can distinguish who is speaking and who is being addressed. Some dialogue leaves this ambiguous.

On desktop and ArkNchill OS, select **Test translation** in Contextual mode to compare both versions of a longer sentence. The test uses the installed model. Changing the mode takes effect on the next translation.

The subtitle target can differ from the interface language. If a model is missing when you start a manual translation, the dialog links to **AI translation** settings.

Animated signs sometimes repeat the same text on every frame or use separate layers for outlines and shadows. ArkNchill merges these repeated entries before translating them. On Windows, Linux and ArkNchill OS, **Auto** uses up to four CPU threads for translation. A manually selected thread count takes precedence.

When both models are enabled for the same target language, ArkNchill tries Argos first and falls back to M2M100 if the language pair is unavailable or Argos fails.

**Image subtitles and timing on desktop and ArkNchill OS**

For supported image tracks such as Blu-ray PGS, local OCR requires Tesseract and language data for the source language. To align external subtitles, open **Subtitles → Synchronize subtitles** and choose an embedded dialogue track as the timing reference. If you have installed Silero VAD, you can also start speech detection manually. Adjusting the delay yourself cancels any pending synchronization.

**Local profiles** keep settings and playback history on the device. You can play local files and translate subtitles without creating an ArkNchill account.

**Network access** is used for model downloads and update checks. Online catalogs, streams and subtitle searches contact the relevant providers. Depending on the feature, those providers may receive search terms, title identifiers or requests for specific files.

## Downloads

Choose your device below. Each platform has its own update channel, so version numbers can differ. GitHub’s **Latest** badge applies to a single release.

| Platform | Download | Release notes |
| --- | --- | --- |
| Android TV or Google TV · Android 8 or later | [APK 1.7.2](https://github.com/MateuszArk/ArkNchill/releases/download/android-tv/ArkNchill-1.7.2-Android-TV.apk) | [Android TV updates](https://github.com/MateuszArk/ArkNchill/releases/tag/android-tv) |
| Windows x64 | [EXE 1.7.2](https://github.com/MateuszArk/ArkNchill/releases/download/windows-app/ArkNchill-1.7.2-Windows-x64.exe) | [Windows updates](https://github.com/MateuszArk/ArkNchill/releases/tag/windows-app) |
| Arch Linux or CachyOS · x86_64 · Python 3.14 | [TAR.GZ 1.7.2](https://github.com/MateuszArk/ArkNchill/releases/download/linux-app/ArkNchill-1.7.2-Linux-x86_64.tar.gz) | [Linux updates](https://github.com/MateuszArk/ArkNchill/releases/tag/linux-app) |
| ArkNchill OS · x86_64 UEFI | [ISO 0.8 and setup guide](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) | [OS app 1.7.2](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) |

**Already installed?** Open **Settings → Check for updates**. On Android TV 1.6.0 and later, open **Settings → Updates → Check for updates**. On ArkNchill OS 0.8 this updates the app without reinstalling the system. If your Windows, Linux or Android TV installation predates separate update channels, install the current package for your platform once.

**Startup checks** · Starting with Windows 1.6.6 and Linux, Android TV and OS app 1.6.5, ArkNchill checks its own GitHub channel a few seconds after launch. A new version appears in the lower-right corner outside playback. Choose **Update** to download it or **Remind me later** to postpone for 24 hours. You can turn off startup checks in Settings. Manual checks remain available. Android asks you to confirm installation.

**Windows and Linux** · Confirm **Download and install** once. ArkNchill verifies the download and reopens automatically. Profiles stay separate. Linux removes older, unmodified versions managed by the updater after the new version starts.

**Windows 1.7.2** · The in-app updater can use a 4.63 MiB patch on compatible installations of 1.7.1. Other versions use the full installer. For a manual installation, download the EXE above.

## Screenshots

**ArkNchill 1.6.1** · Select any image to open the full 1920 × 1080 capture. The examples use demo profiles, sample artwork and simulated playback, catalog and browser data.

### Windows and Linux

Both desktop editions share this interface. The screenshots below were captured on Linux.

[![Amber Library with Frieren selected, a Resume button and progress bars on the Continue watching posters](./assets/screenshots/library.png)](./assets/screenshots/library.png)

| Series and episodes | Player |
| :---: | :---: |
| [![Series details with a service link, season selector and episode progress](./assets/screenshots/series.png)](./assets/screenshots/series.png) | [![Playback controls with gamepad hints and an English-to-Polish translation in progress](./assets/screenshots/player.png)](./assets/screenshots/player.png) |

| Streaming services | Built-in browser |
| :---: | :---: |
| [![Streaming shortcuts with Open Browser selected](./assets/screenshots/streaming.png)](./assets/screenshots/streaming.png) | [![New tab with bookmarks, recently opened sites and session preferences](./assets/screenshots/browser.png)](./assets/screenshots/browser.png) |

<details>
<summary><strong>Layouts, catalogs and search</strong></summary>

| Aurora layout | Appearance |
| :---: | :---: |
| [![Library with landscape cards and a thumbnail selector for featured titles](./assets/screenshots/aurora.png)](./assets/screenshots/aurora.png) | [![Amber layout preview with controls for interface size, button color, focus outline and slideshow](./assets/screenshots/appearance.png)](./assets/screenshots/appearance.png) |

| Add-ons | Custom category |
| :---: | :---: |
| [![Installed catalogs and subtitle providers with reorder and remove controls](./assets/screenshots/addons.png)](./assets/screenshots/addons.png) | [![Category editor with filters for genre, year range and rating](./assets/screenshots/catalog.png)](./assets/screenshots/catalog.png) |

| On-screen keyboard | Choose a profile |
| :---: | :---: |
| [![Searching for Frieren with the on-screen keyboard](./assets/screenshots/search.png)](./assets/screenshots/search.png) | [![Two local profiles and the Add profile button](./assets/screenshots/picker.png)](./assets/screenshots/picker.png) |

</details>

<details>
<summary><strong>Audio, subtitle translation and profiles</strong></summary>

| Audio matching | Local subtitle translation |
| :---: | :---: |
| [![Polish audio with Search and download selected](./assets/screenshots/audio.png)](./assets/screenshots/audio.png) | [![Argos set to Fast mode with an English-to-Polish model available to install](./assets/screenshots/ai.png)](./assets/screenshots/ai.png) |

| Volume controls | Video decoding |
| :---: | :---: |
| [![Separate sliders for interface sounds and default player volume](./assets/screenshots/sound.png)](./assets/screenshots/sound.png) | [![Video quality, GPU acceleration and software decoding controls](./assets/screenshots/performance.png)](./assets/screenshots/performance.png) |

[![Switch, edit or delete the current local profile](./assets/screenshots/profiles.png)](./assets/screenshots/profiles.png)

On Windows, Linux and ArkNchill OS, move up or down the **Settings** list to preview a category. Press **Right** to enter a panel and **Left / Right** to adjust a slider. **Back** or **Esc** closes the current picker, returns to the category list or leaves Settings when the list has focus.

On desktop and ArkNchill OS, open **Settings → Appearance → Layout** to choose **Amber** or **Aurora**. Set the button and focus colors independently, adjust the slideshow interval or switch on snowfall. You can also change the timer, interface size, drawer transparency and top bar alignment. **Add-ons** manages catalogs and subtitle sources. **Check for updates** links to GitHub and the app and update folders on desktop. On Android TV, **App storage** shows the file paths and links to Android settings.

</details>

### ArkNchill OS

[![ArkNchill OS Library in Aurora with Local media in the navigation bar and gamepad shortcuts](./assets/screenshots/os-library.png)](./assets/screenshots/os-library.png)

| System settings | Display selection |
| :---: | :---: |
| [![Fullscreen lock, hardware, connections, volume and power controls](./assets/screenshots/system.png)](./assets/screenshots/system.png) | [![Automatic selection of an external 4K monitor with single screen, mirror and extend options](./assets/screenshots/displays.png)](./assets/screenshots/displays.png) |

Open **Settings → System → Displays** to choose a screen. This example uses a simulated 1080p built-in display and an active external 4K monitor.

## Installation

<details>
<summary><strong>Android TV and Google TV</strong></summary>

Transfer the APK to your TV using a USB drive. Open it in a file manager, allow that file manager to install unknown apps if prompted, then install ArkNchill. You can turn the permission off afterwards.

</details>

<details>
<summary><strong>Windows</strong></summary>

Run the downloaded EXE and follow the installer prompts. Launch ArkNchill from the Start menu.

If an older build fails to start or shows a `ChildPath` error, run the current EXE from [Downloads](#downloads). Your profiles are stored separately.

</details>

<details>
<summary><strong>Arch Linux and CachyOS</strong></summary>

Open a terminal in the folder containing the downloaded archive and run these commands in order.

```bash
tar -xzf ArkNchill-1.7.2-Linux-x86_64.tar.gz
cd ArkNchill
bash install.sh
```

Run the installer as your regular desktop user. If dependencies are missing, the installer may offer to update the system and install packages through pacman. Review the proposed changes before confirming.

</details>

## ArkNchill OS

ArkNchill OS boots directly into the media center on a compatible x86_64 UEFI PC. Use it on a mini PC connected to a TV, a laptop or a docked handheld. For a computer you also use for work or gaming, the standalone app lets you keep your current operating system.

- **Try your hardware first.** Boot the USB drive in Live mode to test Wi-Fi, sound, your display, USB receivers and controllers. Live changes are temporary.
- **Check the battery.** On devices that report a system battery, open **Settings → System** or the screen options drawer for the charge level and charging status.
- **Adjust system volume.** Standard volume and mute keys work in the app and built-in browser when the OS delivers those keys. Hold a volume key to repeat in 5% steps. Hardware support varies by device.
- **Lock fullscreen.** Under **Settings → System**, turn **Always at fullscreen** on to disable window switching. Turn it off to use Y, F or F11 without changing your preference.
- **Connect a TV.** After updating the app, open **Settings → System → Displays**. Auto prefers an external display. Choose a specific screen, mirror compatible displays or extend the desktop.
- **Play local media.** Open a USB drive or use a compatible optical drive for DVD-Video and Blu-ray. Encrypted discs and interactive menus may not work.

[USB and installation guide](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) · **Installation erases the selected drive.** Back it up first. Once installed, use **Settings → Check for updates** for app updates without rewriting the USB drive.

## Built-in browser and streaming services

**Bookmarks** appear on the new tab page. Choose **Edit** to reorder them or retry missing and damaged icons. The browser can use a site's icon after a redirect between its main address and the `www` version without changing the saved link. For HTTPS bookmarks, ArkNchill can request the icon and the public home page from the site or its www address. It saves icons locally with your profile and shows the first letter of the site name if no icon is available.

<details>
<summary><strong>Android TV and Google TV · browse with a remote</strong></summary>

Choose **Open Browser** in Streaming services. Move the dot with the D-pad and press **OK** to click. Keep moving past the top or bottom edge to scroll. Hold **OK** over a link or text to copy it.

Press **Back** to open the menu. From there you can return to the previous page, search, paste, manage up to four tabs or exit. Switching tabs may reload a page. **History** keeps up to 40 recent page addresses per profile. Use **Clear history** to remove the list. This does not clear WebView cookies or sign you out. WebView site data may be shared across TV profiles.

</details>

### Windows, Linux and ArkNchill OS

On **Windows, Arch Linux, CachyOS and ArkNchill OS**, open **Streaming services** to use YouTube, Crunchyroll, Netflix, Prime Video or Disney+ through their official websites in the built-in Chromium browser. **Open Browser** opens the bookmarks page. You can enter a web address, manage tabs and history, and choose a temporary or remembered browser session. Each service controls sign-in and playback. Protected video may require Widevine and compatible codecs, and some services restrict playback in embedded browsers.

**Save a page** with the star on the toolbar or **Ctrl+D**. To rearrange two or more bookmarks, open a new tab, choose **Edit**, select a tile, then choose **Move bookmark** and its new position. **Back** cancels the move.

**Browse with a controller** using **LB** to toggle the pointer over the page and toolbar. Move it with the right stick or D-pad and press **A** to click. **RB** switches tabs. Use **F2** on a keyboard to focus the toolbar or **Ctrl+L** to enter an address.

**Choose what to keep.** All browser tabs share one session. Streaming shortcuts use separate sessions. A temporary session discards its site data when you close the browser. Bookmarks and saved history are separate, unencrypted files in your profile. Open **History → Save history on this device** to keep up to 100 eligible addresses. Turning it off deletes the saved history file.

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

Open **Local Disk** to play your own files. To browse online, open the Library and choose a title. Use a service or playback source you have permission to access. A catalog lists titles and artwork. It does not provide playback on its own.

**Watching a series?** Select **Season 1 ▾** to change seasons. Episodes appear directly below the selector. Press **Down** to reach the first episode. Special episodes appear last in the season list when the catalog provides them. **Back** from playback sources returns to the selected episode. On Android TV, **Next** appears near the end when another episode is available. With the controls hidden, press **Up** and then **OK** to open its sources.

**Switch episodes during playback** on Windows, Linux, ArkNchill OS and Android TV with the stacked cards in the top-right corner. The panel opens on the current season and highlights the playing episode. Select another season at the top or pick an episode to see sources, versions and audio search progress. On desktop and ArkNchill OS, press **Up** from the timeline and **A** to open the list. Press **Left** and **A** to select a season.

<details>
<summary><strong>Connect an add-on from your computer, phone or USB drive</strong></summary>

**Organize your Library.** In **Add-ons**, choose **Reorder** (↕) next to a catalog provider and move it up or down to preview the order. Confirm to save it to the current profile, or press **Back** to cancel. Once another catalog is installed, you can remove the built-in catalog and restore it from the same screen.

ArkNchill supports add-ons for catalogs, subtitles, and playback sources. Each add-on has a manifest URL ending in `/manifest.json`. If an add-on requires configuration, choose your settings on its website first and copy the URL it generates.

### On Windows and Linux

1. Copy the full manifest URL to your clipboard.
2. Open **Add-ons → Add add-on** in ArkNchill. The app reads the URL from your clipboard and fetches the manifest.
3. Check that the add-on appears in the list.

### On Android TV

Choose **Add-ons → More add-ons (open browser)**. Select a manifest link and choose **Open in Add-ons**. Review the address before confirming. Alternatively, hold **OK** over the link, choose **Copy**, then exit the browser and select **Paste manifest link** in Add-ons. Use direct import for private links to keep them out of the system clipboard.

To paste a link from your phone, open **Add-ons → Send link from phone**. Scan the QR code, paste the manifest URL and confirm the domain on your TV. Use a trusted local network because the link is sent over HTTP. The code works once and expires after two minutes.

Open **Add-ons → Add manifest** to enter a URL, or import `manifestlink.txt` from a USB drive. The file should contain just one manifest URL.

**Streaming Catalogs** is available directly under **Add-ons → Add manifest** on TV. For USB import, save [manifestlink.txt](https://github.com/MateuszArk/ArkNchill/raw/refs/heads/main/examples/streaming-catalogs/manifestlink.txt) at the root of the drive. You can also [view the catalog QR code](./examples/streaming-catalogs/qr.svg).

Keep personal manifest URLs private. They can contain account credentials.

</details>

## Audio matching

Choose a preferred language in **Settings → Audio**. For example, select Polish to see sources with Polish audio above the full list. A language match can include a dub, voice-over or commentary. Some providers omit track labels or block inspection.

| Mode | What happens when you choose a title | Availability |
| --- | --- | --- |
| Off | Skip automatic audio checks and downloads. | All platforms |
| Search only | Check available streams for matching tracks and prefer the selected language during playback. | All platforms |
| Search and stream · Search and download | Look for a separate soundtrack if the selected source lacks your language. Your **External audio** setting determines which mode appears. | Windows, Linux and ArkNchill OS |

Want to watch with subtitles instead? Select **Stop** and choose a source manually to skip the external audio check for that selection. **Search again** restarts the check without leaving the list.

**Keep your picture and change the soundtrack.** For example, start the 4K version of an episode, then choose a Polish track from a 720p version. Choosing a different version in the episode list still changes the whole video.

- **Windows, Linux and ArkNchill OS** · Open **Audio → Find audio** and select a track for the same movie or episode. The track streams by default. To download it before playback, change **External audio** from **Streaming** to **Download** in the player or under **Settings → Audio**. Use **Search for audio online** to check additional providers. If the timing differs, adjust the audio delay in the player.
- **Android TV** · For seekable, on-demand titles from the catalog, open **Audio → Audio from another source**. Choose **Stream** (default) or **Download** above the list. Downloads store only the selected audio for the current player session, up to 512 MiB per track. You can use this option even when automatic audio search is off. Choose **Restore original audio** to switch back. If the other track cannot be used or its duration differs too much, the player restores the original audio.

Your profile remembers the choice between streaming and downloading. Streaming starts after buffering on supported sources. On Windows, Linux and ArkNchill OS, the second source must support seeking by HTTP byte range. If a file contains both audio and video, listening to the whole track can still transfer most of that file. Two cuts of the same length can have different dialogue timing.

When the preferred audio track plays, subtitles and automatic translation start off. You can turn subtitles back on in the player.

## Controls and local profiles

**Home navigation** · On Windows, Linux and ArkNchill OS, press **RB** to move through Library, My list, Local disk (Local media on ArkNchill OS), Movies, Series and Add-ons. The next four steps highlight Search, Settings, the add-on manager and Streaming services. Press **A** to open a shortcut. After Streaming, **RB** returns to the top of Library. **LB** follows the same route in reverse.

On Android TV, open **Settings** and highlight **Interface volume** or **Player volume**. Press **Left** or **Right** to adjust the slider in 5% steps. Press **Up** or **Down** to move between rows. Changes save automatically.

On Android TV, **R1** and **L1** cycle through the TV tabs in both directions. From Settings, **R1** returns to Library.

**From the couch**, browse with the D-pad and enter titles on the on-screen keyboard. On Windows, Linux and ArkNchill OS, adjust the size of the interface and keyboard under **Settings → Appearance**. Controller prompts adapt to recognized Xbox, PlayStation and Switch controllers. On Android TV, the remote can reach every subtitle timing action, including **OK**, in one scrollable list.

<details>
<summary><strong>Control the player with a gamepad</strong></summary>

Press **Up** on the D-pad to focus the timeline, **Left / Right** to seek in five-second steps and **Down** to return to the buttons.

On Windows, Linux and ArkNchill OS, use **LB** to show or hide the controls. On Windows and Linux, **RB** activates **Skip intro** or **Next** when shown. An opening needs a clearly marked chapter before you can skip it. On ArkNchill OS, **RB** starts the next episode when the button appears. **X** opens subtitle timing on Xbox. Press **X** again to match a spoken line. Use **Left / Right** to adjust the timing. Press **Down** to select **Match a line**, **Right** for **Done** and **Up** to return to the slider. Press **A** to confirm.

Audio and subtitle lists open over the video. For translation, select the sparkle button next to a track. The letters on the button show the target language. Subtitle and translation notices stay above the controls. Active percentage updates remain visible until completion. Results, errors and notices without a percentage disappear after 15 seconds. The bar under the message shows the time remaining.

</details>

**On a shared device**, create a local profile for each viewer. Each profile keeps its own viewing history and preferences. Add an optional four-digit PIN to restrict access through the profile picker. On desktop and ArkNchill OS, saved browser sessions are also separate for each profile. A profile PIN does not encrypt files on disk.

**Delete a profile** from **Settings → Profiles → Delete profile** on desktop and ArkNchill OS, or **Settings → Delete profile** on Android TV. Confirm the deletion and enter the profile PIN if one is set. This permanently removes the active profile’s settings, lists and history. On TV, sign out of websites separately because WebView cookies may be shared.

## FAQ

<details>
<summary><strong>Is ArkNchill free? Do I need an account?</strong></summary>

The packages on this page are free to download. Local playback and on-device translation do not require an ArkNchill account. Third-party services may require their own login or subscription.

</details>

<details>
<summary><strong>Does ArkNchill include movies or TV subscriptions?</strong></summary>

No. You supply your own media or connect services you have access to. A catalog can show posters and descriptions without providing a playable source.

</details>

<details>
<summary><strong>What works offline? Do I need a dedicated GPU?</strong></summary>

You can play local media and translate local subtitles once the required models are installed. Desktop and OS translation runs on the CPU. Android TV uses on-device ML Kit. Online catalogs, streams, model downloads and update checks need a connection.

</details>

<details>
<summary><strong>Why does a 4K stream still stutter with 1080p selected on TV?</strong></summary>

A quality limit can select a lower resolution when the stream provides one. It cannot convert a fixed 4K source into a lower-bandwidth stream. Choose a separate 1080p source to reduce network and decoding requirements.

</details>

<details>
<summary><strong>Why are the version numbers different?</strong></summary>

Windows, Linux, Android TV and the ArkNchill OS app update independently. Use the update check on your device. The OS image has its own version because app updates can ship without a new system image.

</details>

---

[Release notes](https://github.com/MateuszArk/ArkNchill/releases) · [Report a problem](https://github.com/MateuszArk/ArkNchill/issues)

This repository hosts downloads and documentation. Use the packages above to install ArkNchill. GitHub’s automatic source archives contain the repository files.
