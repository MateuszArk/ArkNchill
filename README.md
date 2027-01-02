![ArkNchill](./assets/arknchill.svg)

**ArkNchill is a media center app for Windows, Linux and Android TV.** Use a remote, gamepad, mouse or keyboard to browse movies and series, play your own files, switch audio tracks and translate subtitles on your device.

[Downloads](#downloads) · [Screenshots](#screenshots) · [Installation](#installation) · [First playback](#first-playback) · [Catalog](#arknchill-catalog) · [Audio](#audio-matching) · [Subtitles](#privacy-and-on-device-translation) · [Browser](#built-in-browser-and-streaming-services) · [FAQ](#faq)

## Downloads

Install the app on your existing device. ArkNchill is free to download. You supply your own media or use services you have access to.

| Platform | Download | Release notes |
| --- | --- | --- |
| Windows x64 | [EXE 1.7.7](https://github.com/MateuszArk/ArkNchill/releases/download/windows-app/ArkNchill-1.7.7-Windows-x64.exe) | [Windows updates](https://github.com/MateuszArk/ArkNchill/releases/tag/windows-app) |
| Arch Linux or CachyOS · x86_64 · Python 3.14 | [TAR.GZ 1.7.7](https://github.com/MateuszArk/ArkNchill/releases/download/linux-app/ArkNchill-1.7.7-Linux-x86_64.tar.gz) | [Linux updates](https://github.com/MateuszArk/ArkNchill/releases/tag/linux-app) |
| Android TV or Google TV · Android 8 or later | [APK 1.7.7](https://github.com/MateuszArk/ArkNchill/releases/download/android-tv/ArkNchill-1.7.7-Android-TV.apk) | [Android TV updates](https://github.com/MateuszArk/ArkNchill/releases/tag/android-tv) |

**Already installed?** Open **Settings → Check for updates** or, on Android TV, **Settings → Updates → Check for updates**. Each platform has its own update channel. GitHub’s **Latest** label highlights only one of them.

<details>
<summary><strong>Automatic checks and smaller Windows updates</strong></summary>

ArkNchill checks its platform’s GitHub channel a few seconds after launch. A prompt appears outside playback. Choose **Update** to download the new version or **Remind me later** to dismiss the prompt until your next launch. If the first check fails, ArkNchill tries again once after 30 seconds. You can turn off startup checks in Settings and still check manually. Android asks you to confirm installation.

**Windows and Linux** · Confirm **Download and install** once. ArkNchill verifies the download and reopens automatically. Profiles stay separate. Linux removes older, unmodified versions managed by the updater after the new version starts.

**Windows 1.7.7** · The in-app updater can use a 4.91 MiB patch on compatible installations of **1.7.6**. Other versions use the full installer. For a manual installation, download the EXE above.

ArkNchill added startup checks in version 1.6.6 for Windows and 1.6.5 for Linux and Android TV. If your installation predates separate update channels, install the current package for your platform once.

</details>

## Screenshots

**ArkNchill 1.7.3 on Linux** · Windows shares the same desktop interface. Select an image for the full 1920 × 1080 view.

*Captured with demo profiles, sample artwork, simulated catalog results and test media. Service links do not guarantee availability.*

[![Amber layout with The Apothecary Diaries, a Resume button and progress bars on the Continue watching posters](./assets/screenshots/library.webp)](./assets/screenshots/library.webp)

| Aurora layout | Series and services |
| :---: | :---: |
| [![Wide thumbnails in the Aurora library with Thunderbolts selected](./assets/screenshots/aurora.webp)](./assets/screenshots/aurora.webp) | [![Frieren series page with service links, a season selector and watched episodes](./assets/screenshots/series.webp)](./assets/screenshots/series.webp) |

| Player | Switch episodes |
| :---: | :---: |
| [![Playback controls, timeline and episode shortcut](./assets/screenshots/player.webp)](./assets/screenshots/player.webp) | [![Season picker and the current episode highlighted in the player](./assets/screenshots/episodes.webp)](./assets/screenshots/episodes.webp) |

<details>
<summary><strong>Audio tracks, subtitles and translation</strong></summary>

| Audio tracks | Subtitles |
| :---: | :---: |
| [![Audio track menu over the video with language choices and an option to add a file](./assets/screenshots/tracks.webp)](./assets/screenshots/tracks.webp) | [![Subtitle tracks with timing controls and translation buttons marked PL](./assets/screenshots/subtitles.webp)](./assets/screenshots/subtitles.webp) |

| Audio matching | On-device translation |
| :---: | :---: |
| [![Audio language, track search and external audio streaming settings](./assets/screenshots/audio.webp)](./assets/screenshots/audio.webp) | [![Translation language and mode settings for Argos and M2M100](./assets/screenshots/ai.webp)](./assets/screenshots/ai.webp) |

</details>

<details>
<summary><strong>Profiles, appearance, controller shortcuts and the browser</strong></summary>

| Local profiles | Appearance |
| :---: | :---: |
| [![Profile picker with four example profiles and an Add profile button](./assets/screenshots/profiles.webp)](./assets/screenshots/profiles.webp) | [![Amber layout, accent colors and slideshow settings](./assets/screenshots/appearance.webp)](./assets/screenshots/appearance.webp) |

| Streaming services | Browser |
| :---: | :---: |
| [![Streaming shortcuts and Open Browser](./assets/screenshots/streaming.webp)](./assets/screenshots/streaming.webp) | [![New tab with bookmarks and browser data controls](./assets/screenshots/browser.webp)](./assets/screenshots/browser.webp) |

| Player controls | Catalog settings |
| :---: | :---: |
| [![Keyboard and gamepad shortcuts for the player](./assets/screenshots/controls.webp)](./assets/screenshots/controls.webp) | [![Category ordering and preferred streaming services](./assets/screenshots/catalog.webp)](./assets/screenshots/catalog.webp) |

</details>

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
tar -xzf ArkNchill-1.7.7-Linux-x86_64.tar.gz
cd ArkNchill
bash install.sh
```

Run the installer as your regular desktop user. If dependencies are missing, the installer may offer to update the system and install packages through pacman. Review the proposed changes before confirming.

</details>

### Add ArkNchill to Steam on Windows and Linux

1. Exit Steam completely using **Steam → Exit**.
2. In ArkNchill, open **Settings → Appearance → Add to Steam** below **Custom theme**. Choose **Add shortcut** and select an account if prompted.
3. Reopen Steam and search your library for **ArkNchill**.

ArkNchill adds the poster, wide tile, background, logo and icon automatically. It preserves custom artwork and reuses an existing shortcut. To export the graphics separately, choose **Save artwork**. On Linux, automatic setup requires native Steam. Steam Flatpak users can export the graphics and apply them manually.

## First playback

Open **Local Disk** to play your own files. To browse online, open the Library and choose a title. Use a service or playback source you have permission to access. A catalog lists titles and artwork. It does not provide playback on its own.

**Watching a series?** Open the poster to see the episode list. ArkNchill highlights the furthest episode you’ve watched. Use the season selector to change seasons and the eye button to mark an episode as watched. Specials appear last when the catalog provides them. Select an episode to see sources, then choose one to play. **Back** from sources returns to the selected episode.

**Series preferences** are beside the season selector. Set audio, subtitles, AI translation and video quality for just that series in your profile. Reset them there to use your profile defaults again.

ArkNchill can prepare sources in the background. You can turn this off in **Settings → Performance**. On Android TV, **Next** appears near the end when another episode is available. With the controls hidden, press **Up** and then **OK** to open its sources.

**Switch episodes during playback** on Windows, Linux and Android TV with the stacked cards in the top-right corner. The panel opens on the current season and highlights the playing episode. Select another season at the top or pick an episode to see sources, versions and audio search progress. On desktop, press **Up** from the timeline and **A** to open the list. Press **Left** and **A** to select a season.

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

## ArkNchill Catalog

Open **Library** to browse trending movies and series, search for a title or explore its seasons and episodes. ArkNchill builds these views using public data from [Trakt](https://trakt.tv/). You can use them without a Trakt account, an API key of your own or an extra add-on.

### Make the Library yours

On desktop, open **Add-ons → Edit · ArkNchill**. On Android TV, open **Add-ons → ArkNchill Catalog** to see your categories.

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

## Audio matching

Choose a preferred language in **Settings → Audio**. For example, select Polish to see sources with Polish audio above the full list. A language match can include a dub, voice-over or commentary. Some providers omit track labels or block inspection.

| Mode | What happens when you choose a title | Availability |
| --- | --- | --- |
| Off | Skip automatic audio checks and downloads. | All platforms |
| Search only | Check available streams for matching tracks and prefer the selected language during playback. | All platforms |
| Search and stream · Search and download | Look for a separate soundtrack if the selected source lacks your language. Your **External audio** setting determines which mode appears. | Windows and Linux |

**Find subtitles** can run alongside **Find audio**. Look above the full list for a match in your preferred subtitle language and, when available, an English track for AI translation. Use the menu beside **Find audio** to turn audio search off or back on for that title in your profile.

Want to watch with subtitles instead? Select **Stop** and choose a source manually to skip the external audio check for that selection. **Search again** restarts the check without leaving the list.

**Keep your picture and change the soundtrack.** For example, start the 4K version of an episode, then choose a Polish track from a 720p version. Choosing a different version in the episode list still changes the whole video.

- **Windows, Linux and ArkNchill OS** · Open **Audio → Find audio** and select a track for the same movie or episode. The track streams by default. To download it before playback, change **External audio** from **Streaming** to **Download** in the player or under **Settings → Audio**. Use **Search for audio online** to check additional providers. If the timing differs, adjust the audio delay in the player.
- **Android TV** · For seekable, on-demand titles from the catalog, open **Audio → Audio from another source**. Choose **Stream** (default) or **Download** above the list. Downloads store only the selected audio for the current player session, up to 512 MiB per track. You can use this option even when automatic audio search is off. Choose **Restore original audio** to switch back. Tracks in your preferred language appear first as results arrive.

**Automatic timing** · After you select an external track, ArkNchill compares short audio samples on your device. Shared sounds can help align different languages, even when the runtimes differ. If the match is uncertain, you can adjust the delay, use the audio as it is or return to the original track. A single delay may need adjusting again after a scene added to just one version.

Your profile remembers the choice between streaming and downloading. Streaming starts after buffering on supported sources. On Windows, Linux and ArkNchill OS, the second source must support seeking by HTTP byte range. If a file contains both audio and video, listening to the whole track can still transfer most of that file. Two cuts of the same length can have different dialogue timing.

When the preferred audio track plays, subtitles and automatic translation start off. You can turn subtitles back on in the player.

## Privacy and on-device translation

**Subtitle translation runs on your device.** Once the required models are installed, you can translate local subtitle files offline. ArkNchill does not send subtitle text to a cloud translation service. You do not need an API key or a translation subscription.

- **Windows and Linux** run Argos or M2M100 translation models on the CPU using CTranslate2.
- **Android TV and Google TV** use Google ML Kit for on-device translation. The SDK downloads language packs as needed and [sends usage and performance metrics to Google](https://developers.google.com/ml-kit/terms).

On Windows and Linux, open **Settings → AI translation** to set **Translation mode** for Argos and M2M100 separately. **Fast** is the default and translates each subtitle on its own. **Contextual** tries pairs of adjacent cues. **Extended** considers up to four cues and falls back to shorter groups if it cannot reliably align the result. Starting with 1.6.7, Extended also reviews the translated track before playback starts. Fast and Contextual can begin playback sooner. The original timing stays intact. If the combined text cannot be split reliably, the app keeps the separate translations.

On Android TV, open **Settings → Playback → AI-translated subtitles → Translation mode**. **Fast** translates lines separately. **Contextual** can join fragments of one sentence across two subtitles. **Extended** uses speaker labels and checks difficult lines again within a fixed budget. Android devices flagged as low on memory default to Fast. Others default to Contextual. All three modes use ML Kit and store the selection per profile.

The source language and available speaker labels affect how well ArkNchill can distinguish who is speaking and who is being addressed. Some dialogue leaves this ambiguous.

On desktop, select **Test translation** in Contextual mode to compare both versions of a longer sentence. The test uses the installed model. Changing the mode takes effect on the next translation.

The subtitle target can differ from the interface language. If a model is missing when you start a manual translation, the dialog links to **AI translation** settings.

Animated signs sometimes repeat the same text on every frame or use separate layers for outlines and shadows. ArkNchill merges these repeated entries before translating them. On Windows and Linux, **Auto** uses up to four CPU threads for translation. A manually selected thread count takes precedence.

When both models are enabled for the same target language, ArkNchill tries Argos first and falls back to M2M100 if the language pair is unavailable or Argos fails.

**Image subtitles and timing on desktop**

For supported image tracks such as Blu-ray PGS, local OCR requires Tesseract and language data for the source language. To align external subtitles, open **Subtitles → Synchronize subtitles** and choose an embedded dialogue track as the timing reference. If you have installed Silero VAD, you can also start speech detection manually. Adjusting the delay yourself cancels any pending synchronization.

**Local profiles** keep settings and playback history on the device. You can play local files and translate subtitles without creating an ArkNchill account.

**Network access** is used for model downloads and update checks. Online catalogs, streams and subtitle searches contact the relevant providers. Depending on the feature, those providers may receive search terms, title identifiers or requests for specific files.

## Built-in browser and streaming services

**Page zoom and video** · In **Open Browser**, adjust each tab from 50% to 200% and reset it to 100%. If a site has no full-screen control, try the video button on the toolbar while the player is visible. Some embedded players and custom on-screen controls may be incompatible.

**Bookmarks** appear on the new tab page. Choose **Edit** to reorder them or retry missing and damaged icons. The browser can use a site's icon after a redirect between its main address and the `www` version without changing the saved link. For HTTPS bookmarks, ArkNchill can request the icon and the public home page from the site or its www address. It saves icons locally with your profile and shows the first letter of the site name if no icon is available.

<details>
<summary><strong>Android TV and Google TV · browse with a remote</strong></summary>

Choose **Open Browser** in Streaming services. Move the dot with the D-pad and press **OK** to click. Keep moving past the top or bottom edge to scroll. Hold **OK** over a link or text to copy it. Move up at the top edge to reach the toolbar. Select the percentage to change the zoom. Press **Back** to exit full-screen video.

Press **Back** to open the menu. From there you can return to the previous page, search, paste, manage up to four tabs or exit. Switching tabs may reload a page. **History** lists up to 40 recent addresses. Turn on **Save history** to keep them across sessions. **Clear history** removes the list and keeps you signed in.

Android 9 and later keep saved sessions separate by profile. **Clear site data** closes the browser and schedules cleanup for its next launch. If cleanup fails, the browser opens a fresh temporary session and retries the next time it opens. WebView can leave temporary files on disk until then. Bookmarks and history are separate. Android 8 supports temporary sessions only.

</details>

### Windows and Linux

On **Windows, Arch Linux and CachyOS**, open **Streaming services** to use YouTube, Crunchyroll, Netflix, Prime Video or Disney+ through their official websites in the built-in Chromium browser. **Open Browser** opens the bookmarks page. You can enter a web address, manage tabs and history, and choose a temporary or remembered browser session. Each service controls sign-in and playback. Protected video may require Widevine and compatible codecs, and some services restrict playback in embedded browsers.

**Keyboard shortcuts** · Use **Ctrl+Plus** or **Ctrl+Minus** to change page zoom and **Ctrl+0** to reset it. **Shift+F11** expands a visible video. Press **Esc** to return to the page.

**Save a page** with the star on the toolbar or **Ctrl+D**. To rearrange two or more bookmarks, open a new tab, choose **Edit**, select a tile, then choose **Move bookmark** and its new position. **Back** cancels the move.

**Browse with a controller** using **LB** to toggle the pointer over the page and toolbar. Move it with the right stick or D-pad and press **A** to click. **RB** switches tabs. Use **F2** on a keyboard to focus the toolbar or **Ctrl+L** to enter an address.

**Choose what to keep.** All browser tabs share one session. Streaming shortcuts use separate sessions. A temporary session uses separate site data. If a saved session is locked or cleanup is pending, the browser can open temporarily and retry cleanup on the next launch. Bookmarks and saved history are separate, unencrypted files in your profile. Open **History → Save history on this device** to keep up to 100 eligible addresses. Turning it off deletes the saved history file.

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
- **Linux** — `~/.local/share/arknchill/streaming` or `$XDG_DATA_HOME/arknchill/streaming` if configured

Treat these folders as private. Session cookies can grant access to an account.

</details>

## Controls and local profiles

**Home navigation** · On Windows and Linux, press **RB** to move through Library, My list, Local disk, Movies, Series and Add-ons. The next four steps highlight Search, Settings, the add-on manager and Streaming services. Press **A** to open a shortcut. After Streaming, **RB** returns to the top of Library. **LB** follows the same route in reverse.

On Android TV, open **Settings** and highlight **Interface volume** or **Player volume**. Press **Left** or **Right** to adjust the slider in 5% steps. Press **Up** or **Down** to move between rows. Changes save automatically.

On Android TV, **R1** and **L1** cycle through the TV tabs in both directions. From Settings, **R1** returns to Library.

**From the couch**, browse with the D-pad and enter titles on the on-screen keyboard. On Windows and Linux, adjust the size of the interface and keyboard under **Settings → Appearance**. Controller prompts adapt to recognized Xbox, PlayStation and Switch controllers. On Android TV, the remote can reach every subtitle timing action, including **OK**, in one scrollable list.

<details>
<summary><strong>Customize the desktop layout and navigate Settings</strong></summary>

On Windows and Linux, move up or down the **Settings** list to preview a category. Press **Right** to enter a panel and **Left / Right** to adjust a slider. **Back** or **Esc** closes the current picker, returns to the category list or leaves Settings when the list has focus.

On desktop, open **Settings → Appearance → Layout** to choose **Amber** or **Aurora**. Set the button and focus colors independently, adjust the slideshow interval or switch on snowfall. You can also change the timer, interface size, drawer transparency and top bar alignment. **Add-ons** manages catalogs and subtitle sources. **Check for updates** links to GitHub and the app and update folders on desktop. On Android TV, **App storage** shows the file paths and links to Android settings.

</details>

<details>
<summary><strong>Control the player with a gamepad</strong></summary>

Press **Up** on the D-pad to focus the timeline, **Left / Right** to seek in five-second steps and **Down** to return to the buttons.

On Windows and Linux, use **LB** to show or hide the controls. **RB** activates **Skip intro** or **Next** when shown. An opening needs a clearly marked chapter before you can skip it. **X** opens subtitle timing on Xbox. Press **X** again to match a spoken line. Use **Left / Right** to adjust the timing. Press **Down** to select **Match a line**, **Right** for **Done** and **Up** to return to the slider. Press **A** to confirm.

Audio and subtitle lists open over the video. For translation, select the sparkle button next to a track. The letters on the button show the target language. Subtitle and translation notices stay above the controls. Active percentage updates remain visible until completion. Results, errors and notices without a percentage disappear after 15 seconds. The bar under the message shows the time remaining.

</details>

**On a shared device**, create a local profile for each viewer. Each profile keeps its own viewing history and preferences. Add an optional four-digit PIN to restrict access through the profile picker. On desktop, saved browser sessions are also separate for each profile. A profile PIN does not encrypt files on disk.

**Delete a profile** from **Settings → Profiles → Delete profile** on desktop, or **Settings → Delete profile** on Android TV. Confirm the deletion and enter the profile PIN if one is set. This permanently removes the active profile’s settings, lists and history. On TV, sign out of websites separately because WebView cookies may be shared.

## Catalog privacy

ArkNchill requests public title data and images from Trakt. These requests may include search terms, title identifiers, filters and a language for descriptions. ArkNchill does not sign you in to Trakt or sync your profile, PIN, personal lists or viewing history with Trakt. Requests for individual titles can reveal your interests.

Compatible search add-ons receive your search terms. Automatic service lookup sends an IMDb or TMDB identifier to Wikidata. For anime, ArkNchill can also request official links from AniList using the anime ID. You can turn it off in **Add-ons → ArkNchill Catalog**. Choosing regional offers opens TMDB with the title identifier and your selected country. Opening a service may send it a title identifier or search query. Like other websites, these providers receive your IP address and apply their own privacy policies. See [Trakt](https://trakt.tv/privacy), [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy) and [TMDB](https://www.themoviedb.org/privacy-policy).

Profile settings are stored on your device. You can change your country in **Edit profile** or delete the profile from **Settings → Profiles**. For questions about the app, [open an issue](https://github.com/MateuszArk/ArkNchill/issues) without including credentials, private links or personal data.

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

You can play local media and translate local subtitles once the required models are installed. The desktop app translates subtitles on the CPU. Android TV uses on-device ML Kit. Online catalogs, streams, model downloads and update checks need a connection.

</details>

<details>
<summary><strong>Why does a 4K stream still stutter with 1080p selected on TV?</strong></summary>

A quality limit can select a lower resolution when the stream provides one. It cannot convert a fixed 4K source into a lower-bandwidth stream. Choose a separate 1080p source to reduce network and decoding requirements.

</details>

<details>
<summary><strong>Why are the version numbers different?</strong></summary>

Windows, Linux and Android TV update independently. Use the update check on your device to find the newest compatible version.

</details>

## ArkNchill OS

**Optional edition for a dedicated media PC.** This separate system boots straight into ArkNchill on an x86_64 UEFI computer. You can use all three apps above without installing it.

[ISO 0.8, USB setup and app update 1.7.7](https://github.com/MateuszArk/ArkNchill/releases/tag/os-app) · **Installing the system erases the selected drive.** Back it up first.

<details>
<summary><strong>Live mode, displays, controls and system updates</strong></summary>

- **Try your hardware first.** Boot the USB drive in Live mode to test Wi-Fi, sound, your display, USB receivers and controllers. Live changes are temporary.
- **Check the battery.** On devices that report a system battery, open **Settings → System** or the screen options drawer for the charge level and charging status.
- **Adjust system volume.** Standard volume and mute keys work in the app and built-in browser when the OS delivers those keys. Hold a volume key to repeat in 5% steps. Hardware support varies by device.
- **Lock fullscreen.** Under **Settings → System**, turn **Always at fullscreen** on to disable window switching. Turn it off to use Y, F or F11 without changing your preference.
- **Connect a TV.** After updating the app, open **Settings → System → Displays**. Auto prefers an external display. Choose a specific screen, mirror compatible displays or extend the desktop.
- **Play local media.** Open a USB drive or use a compatible optical drive for DVD-Video and Blu-ray. Encrypted discs and interactive menus may not work.

The Linux app’s instructions for playback, translation, profiles and browsing also apply here. Look for **Local media** in place of **Local disk**. In the player, **RB** starts the next episode when the button appears.

The system image and the app have separate version numbers. Use **Settings → Check for updates** to update the app without reinstalling the system.

[![System panel with fullscreen, display, input, volume and power options](./assets/screenshots/system.webp)](./assets/screenshots/system.webp)

*System panel from the 1.7.3 OS app running on Linux with a simulated volume level.*

</details>

---

[Release notes](https://github.com/MateuszArk/ArkNchill/releases) · [Report a problem](https://github.com/MateuszArk/ArkNchill/issues)

This repository hosts downloads and documentation. Use the packages above to install ArkNchill. GitHub’s automatic source archives contain the repository files.
