# ArkNchill
A media center for Windows, Linux, and Android TV, designed for gamepads and TV remotes. Play local videos, browse add-on catalogs, and translate subtitles with AI.

ArkNchill to odtwarzacz filmów i seriali na komputer i Android TV. Usiądź wygodnie, wybierz tytuł z katalogu i sprawdź dostępne źródła odtwarzania oraz napisy. Po interfejsie możesz poruszać się pilotem na telewizorze albo padem na komputerze.

## Pobieranie

W zakładce [Releases](https://github.com/MateuszArk/ArkNchill/releases) rozwiń **Assets** przy wybranym wydaniu. Wersja 1.0.0 ma trzy paczki.

| System | Plik |
| --- | --- |
| Android TV lub Google TV od Androida 8.0 | `ArkNchill-1.0.0-Android-TV.apk` |
| Windows 64-bit | `ArkNchill-1.0.0-Windows-x64.exe` |
| Linux x86_64 (CachyOS / Arch, Python 3.14) | `ArkNchill-1.0.0-Linux-x86_64.tar.gz` |

Archiwa **Source code** generowane przez GitHub zawierają dokumentację repozytorium. Do instalacji użyj pliku z tabeli.

## Instalacja na Android TV i Google TV

ArkNchill nie ma w sklepie Google Play. Możesz zainstalować aplikację z pendrive’a bez wpisywania linku pilotem.

1. Na komputerze pobierz plik APK z tego repozytorium. Skopiuj go na pendrive bez rozpakowywania.
2. Podłącz pendrive do telewizora lub przystawki. Otwórz menedżer plików. Jeśli go brakuje, zainstaluj ze sklepu Google Play menedżer obsługujący pamięć USB.
3. Wybierz pamięć USB i otwórz plik APK. Jeśli system zapyta o zgodę na instalację z tego źródła, wybierz **Ustawienia** i zezwól tylko używanemu menedżerowi plików.
4. Wróć do pliku APK, w razie potrzeby otwórz go ponownie i wybierz **Zainstaluj → Otwórz**.
5. Po instalacji cofnij menedżerowi zgodę. Szukaj opcji **Instalowanie nieznanych aplikacji** w ustawieniach aplikacji pod **Specjalny dostęp** lub w sekcji **Bezpieczeństwo i ograniczenia**. Nazwy zależą od producenta.

> Paczka APK działa na urządzeniach z Androidem. Telewizory z systemem webOS lub Tizen wymagają osobnej przystawki z Android TV albo Google TV.

## Instalacja na komputerze

**Windows** — pobierz plik EXE, uruchom go i postępuj zgodnie z komunikatami instalatora.

**CachyOS / Arch Linux** — otwórz terminal w katalogu z pobranym archiwum i wykonaj kolejno poniższe polecenia.

```bash
tar -xzf ArkNchill-1.0.0-Linux-x86_64.tar.gz
cd ArkNchill
bash install.sh
```

Uruchom instalator jako zwykły użytkownik. Jeśli brakuje zależności, instalator może zaproponować aktualizację systemu i instalację pakietów przez pacman. Przed zatwierdzeniem sprawdź listę zmian.

## Jak dodać dodatki

Dodatki zgodne z protokołem Stremio mogą dostarczać katalogi, napisy lub źródła odtwarzania. Każdy dodatek ma własny adres kończący się na `/manifest.json`. Jeśli wymaga konfiguracji, najpierw ustaw opcje na stronie dodatku i skopiuj wygenerowany adres.

### Windows i Linux

1. Skopiuj pełny adres manifestu do schowka.
2. W ArkNchill otwórz **Dodatki → Dodaj dodatek**. Aplikacja odczyta adres ze schowka i pobierze manifest.
3. Sprawdź, czy dodatek pojawił się na liście.

### Android TV

Wybierz **Dodatki → Dodaj manifest** i wpisz pełny adres. Długi link wygodniej przenieść przez USB.

1. Na komputerze utwórz plik tekstowy `manifestlink.txt`. Wklej do niego tylko jeden adres manifestu, bez cudzysłowów i dodatkowego opisu.
2. Zapisz plik na pendrivie i podłącz go do telewizora.
3. W sekcji **Dodatki** wybierz **Dodaj manifest z pliku TXT** i wskaż plik na pendrivie.

### Przykładowe adresy

| Dodatek | Funkcja | Adres do skopiowania |
| --- | --- | --- |
| Cinemeta | Katalog filmów i seriali | `https://v3-cinemeta.strem.io/manifest.json` |
| Anime Kitsu | Katalog anime | `https://anime-kitsu.strem.fun/manifest.json` |
| OpenSubtitles v3 | Napisy | `https://opensubtitles-v3.strem.io/manifest.json` |

**Widać plakaty, ale nie można rozpocząć filmu?** Katalog dostarcza opisy i plakaty. Do odtwarzania potrzebujesz również dodatku ze źródłami dla wybranego tytułu. Korzystaj z treści, do których masz uprawnienia.

**Chroń prywatne linki.** Skonfigurowany adres może zawierać klucz API lub token konta. Nie publikuj go w zgłoszeniach ani na zrzutach ekranu. Po imporcie usuń prywatny plik TXT z pendrive’a.
