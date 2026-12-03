# Screen Light (Światło ekranu)

A fill light made of your Mac's screen, for video calls and photos. Pick a brightness and a
color, click **Light**, and the whole screen glows in that color while the backlight goes to the
level you chose. Any key or click turns it off and brings the old brightness back.

*[Po polsku niżej.](#user-content-po-polsku)*

<p>
  <img src="Screenshots/en-light.jpg" width="260" alt="Screen Light, light appearance">
  <img src="Screenshots/en-dark.jpg" width="260" alt="Screen Light, dark appearance">
</p>
<p>
  <img src="Screenshots/en-menubar-light.jpg" width="300" alt="Menu bar panel, light">
  <img src="Screenshots/en-menubar-dark.jpg" width="300" alt="Menu bar panel, dark">
</p>

*The window and the menu bar panel, in light and dark. The app speaks 43 languages and follows
the system's; more looks (accent colors, tinted glass) are in the [Polish section](#user-content-po-polsku).*

## Download and install

1. Download [Screen-Light.zip](https://github.com/EnderNoch/Screen-Light/releases/latest/download/Screen-Light.zip).
2. Open the zip file.
3. Drag **Screen Light.app** into the Applications folder.

Requires macOS 26 or later on a Mac with Apple silicon.

### First launch

The app isn't notarized by Apple, so macOS blocks it the first time:

1. Double-click **Screen Light.app** — a warning appears; close it.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about Screen Light and click **Open Anyway**.

You only need to do this once.

## Languages

Screen Light speaks 43 languages and, like Apple's own apps, simply follows the system: it uses
the first language from your list in System Settings → General → Language & Region, and so does
its name (Screen Light, Światło ekranu, Bildschirmlicht, スクリーンライト…). To run just this app
in another language, add it under **System Settings → General → Language & Region →
Applications**.

Bahasa Indonesia, Bahasa Melayu, Català, Čeština, Dansk, Deutsch, Eesti, English, Español, Français, Hrvatski, Íslenska, Italiano, Latviešu, Lietuvių, Magyar, Nederlands, Norsk, Polski, Português, Română, Slovenčina, Slovenščina, Suomi, Svenska, Tiếng Việt, Türkçe, Ελληνικά, Беларуская, Български, Русский, Српски, Українська, עברית, العربية, فارسی, हिन्दी, বাংলা, ไทย, 한국어, 日本語, 简体中文, 繁體中文.

## What it does

- **Light** — the whole screen (and every connected display) glows in the chosen color.
- **Edge Light** — a band of light around the edges of the screen, modeled on the system's Edge
  Light: it doesn't cover your work, clicks go through it, and it fades around the pointer. A
  slider sets its width.
- **Photo Booth** — while Photo Booth is in front, the edge light turns on by itself around the
  preview, other displays light up fully, and everything goes off when you leave Photo Booth.
- **Brightness dial** — drag along the ring, or click the number and type a value.
- **Colors** — white, warm, pink, cool, or any color from the system color panel.
- **Menu bar** — brightness, colors and both lights at hand. Hide the icon the system way:
  System Settings → Menu Bar → Allow in the Menu Bar.
- **Everything from the system** — language (43 languages), light and dark appearance, accent
  color, the Liquid Glass slider and the icon style (Default, Dark, Clear, Tinted). The app has
  no switches of its own where the system already has one, and changes in Settings show at once.
- **Opens at login** from the first launch; turn that off in System Settings → General → Login
  Items.

The light itself doesn't show up in screenshots — just like the system's Edge Light.

## Building from source

Requires Xcode (for `actool`, which builds the icon):

```bash
./build.sh
```

The script compiles `Sources/`, builds the icon from the `ScreenLight.icon` layers, signs the
app ad hoc, refreshes `Screen-Light.zip` and installs the app in `/Applications` (a running copy
is quit and the new one opened).

| Part | File |
| --- | --- |
| App, window and menu bar (SwiftUI `Window` + `MenuBarExtra`) | `Sources/ScreenLightApp.swift` |
| Settings (`@Observable`, UserDefaults), system accent, login item (`SMAppService`) | `Sources/Model.swift` |
| Backlight, light windows, Edge Light, Photo Booth | `Sources/Light.swift` |
| Window and menu bar panel | `Sources/Views.swift` |
| Translations (the app's name in each language is in `build.sh`) | `Sources/Strings.swift` |
| Icon from Icon Composer | `ScreenLight.icon` |

The backlight is set through the private `DisplayServices` framework (Apple silicon has no public
API for it) and applies to the built-in display; external displays light up with the picture only.

## License

All rights reserved — see [LICENSE](LICENSE). You may download and use the app; the code may not
be copied, redistributed, modified or used to train AI models.

Made by [EnderNoch](https://github.com/EnderNoch) (Atypical Maker) · part of
[Mac Apps](https://github.com/EnderNoch/Mac-Apps).

---

## Po polsku

*[In English above.](#user-content-screen-light-światło-ekranu)*

**Światło ekranu** to lampa doświetlająca z ekranu Maca, do rozmów wideo i zdjęć. Ustawiasz
jasność i kolor, klikasz **Światło** — cały ekran świeci tym kolorem, a podświetlenie idzie na
wybrany poziom. Dowolny klawisz albo kliknięcie gasi światło i przywraca poprzednią jasność.

<p>
  <img src="Screenshots/light-purple.jpg" width="200" alt="Jasny wygląd, akcent fioletowy">
  <img src="Screenshots/light-blue.jpg" width="200" alt="Jasny wygląd, akcent niebieski">
  <img src="Screenshots/light-green.jpg" width="200" alt="Jasny wygląd, akcent zielony">
  <img src="Screenshots/light-tinted.jpg" width="200" alt="Szkło zabarwione">
</p>
<p>
  <img src="Screenshots/dark-purple.jpg" width="200" alt="Ciemny wygląd, akcent fioletowy">
  <img src="Screenshots/dark-orange.jpg" width="200" alt="Ciemny wygląd, akcent pomarańczowy">
  <img src="Screenshots/dark-tinted.jpg" width="200" alt="Ciemny wygląd, szkło zabarwione">
</p>
<p>
  <img src="Screenshots/menubar-light.jpg" width="300" alt="Panel z paska menu, jasny">
  <img src="Screenshots/menubar-dark.jpg" width="300" alt="Panel z paska menu, ciemny">
</p>

*Wygląd idzie za Ustawieniami systemowymi → Wygląd: jasny i ciemny, kolor akcentu (fioletowy,
niebieski, zielony, pomarańczowy) i suwak Liquid Glass przesunięty na „zabarwione”; na dole panel
z paska menu.*

### Języki

Aplikacja mówi w 43 językach i, jak aplikacje Apple, bierze język z systemu — pierwszy z listy w
Ustawieniach systemowych → Ogólne → Język i region; nazwa aplikacji też się tłumaczy. Żeby tylko
ta aplikacja działała w innym języku, dodaj ją w **Ustawieniach systemowych → Ogólne → Język i
region → Aplikacje**.

Bahasa Indonesia, Bahasa Melayu, Català, Čeština, Dansk, Deutsch, Eesti, English, Español, Français, Hrvatski, Íslenska, Italiano, Latviešu, Lietuvių, Magyar, Nederlands, Norsk, Polski, Português, Română, Slovenčina, Slovenščina, Suomi, Svenska, Tiếng Việt, Türkçe, Ελληνικά, Беларуская, Български, Русский, Српски, Українська, עברית, العربية, فارسی, हिन्दी, বাংলা, ไทย, 한국어, 日本語, 简体中文, 繁體中文.

### Pobieranie i instalacja

1. Pobierz [Screen-Light.zip](https://github.com/EnderNoch/Screen-Light/releases/latest/download/Screen-Light.zip).
2. Otwórz plik zip.
3. Przeciągnij **Screen Light.app** do folderu Aplikacje.

Wymaga macOS 26 lub nowszego na Macu z procesorem Apple.

#### Pierwsze uruchomienie

Aplikacja nie jest notaryzowana przez Apple, więc za pierwszym razem macOS ją blokuje:

1. Kliknij dwukrotnie **Screen Light.app**: pojawi się ostrzeżenie, zamknij je.
2. Otwórz **Ustawienia systemowe → Prywatność i ochrona**.
3. Przewiń w dół do komunikatu o Screen Light i kliknij **Otwórz mimo to**.

Wystarczy zrobić to raz.

### Co potrafi

- **Światło** — cały ekran (i każdy podłączony monitor) świeci wybranym kolorem.
- **Doświetlenie ekranem** — pas światła wokół krawędzi, wzorowany na systemowym: nie zasłania
  pracy, kliknięcia przez niego przechodzą, a przy kursorze gaśnie. Grubość ustawiasz suwakiem.
- **Photo Booth** — gdy Photo Booth jest na wierzchu, ramka włącza się sama, inne ekrany świecą
  w całości, a po wyjściu z Photo Booth wszystko gaśnie.
- **Tarcza jasności** — przeciągasz po pierścieniu albo klikasz liczbę i wpisujesz wartość.
- **Kolory** — biały, ciepły, różowy, chłodny albo dowolny z systemowego panelu kolorów.
- **Pasek menu** — jasność, kolory i oba rodzaje światła pod ręką (zrzuty panelu wyżej); ikonę chowa się w
  Ustawieniach systemowych → Pasek menu → Pozwalaj na pasku menu.
- **Wszystko z systemu** — język (43 języki), jasny i ciemny wygląd, kolor akcentu, suwak Liquid
  Glass i styl ikony (Domyślny, Ciemny, Przezroczysty, Zabarwiony). Aplikacja nie ma własnych
  przełączników tam, gdzie system już ma swój, a zmiany w Ustawieniach widać od razu.
- **Otwiera się przy logowaniu** od pierwszego uruchomienia; wyłączasz w Ustawieniach
  systemowych → Ogólne → Rzeczy otwierane podczas logowania.

Samego światła nie widać na zrzutach ekranu, tak samo jak systemowego Edge Light.

### Budowanie ze źródeł

Wymaga Xcode (dla `actool`, który buduje ikonę):

```bash
./build.sh
```

Skrypt kompiluje `Sources/`, buduje ikonę z warstw `ScreenLight.icon`, podpisuje aplikację ad hoc,
odświeża `Screen-Light.zip` i instaluje aplikację w `/Applications` (działająca kopia jest
zamykana, a nowa otwierana).

| Część | Plik |
| --- | --- |
| Aplikacja, okno i pasek menu (SwiftUI `Window` + `MenuBarExtra`) | `Sources/ScreenLightApp.swift` |
| Ustawienia (`@Observable`, UserDefaults), kolor akcentu systemu, otwieranie przy logowaniu (`SMAppService`) | `Sources/Model.swift` |
| Podświetlenie, okna światła, Edge Light, Photo Booth | `Sources/Light.swift` |
| Okno i panel na pasku menu | `Sources/Views.swift` |
| Tłumaczenia (nazwa aplikacji w każdym języku jest w `build.sh`) | `Sources/Strings.swift` |
| Ikona z Icon Composera | `ScreenLight.icon` |

Podświetlenie jest ustawiane przez prywatny framework `DisplayServices` (Apple silicon nie ma do
tego publicznego API) i działa na wbudowany ekran; zewnętrzne monitory świecą tylko obrazem.

### Licencja

Wszelkie prawa zastrzeżone, zobacz [LICENSE](LICENSE). Aplikację wolno pobrać i używać; kodu nie
wolno kopiować, rozpowszechniać, zmieniać ani używać do trenowania modeli AI.

Zrobił [EnderNoch](https://github.com/EnderNoch) (Atypical Maker) · część
[Mac Apps](https://github.com/EnderNoch/Mac-Apps).
