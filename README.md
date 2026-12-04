# HiLighting Web

Sterownik taśm LED działających z aplikacją **HiLighting**, uruchamiany w przeglądarce przez Web Bluetooth. Bez instalowania, bez konta i bez aplikacji z wymaganiem lokalizacji.

A browser-based controller for Bluetooth LED strips sold with the **HiLighting** app (Web Bluetooth, no install).

## Co potrafi

- włączanie i wyłączanie, kolor, jasność (15 poziomów)
- **korekcja kolorów**: gamma, balans bieli, kolejność kanałów (RGB/GRB/…), dzięki czemu kolory nie są wyprane, a biały nie jest niebieski
- **płynne przejścia** między własnymi kolorami, z gotowymi zestawami (zachód słońca, ocean, tęcza, kominek, neon)
- 10 wbudowanych efektów sterownika z regulacją prędkości
- ustawienia zapamiętywane w przeglądarce

## Jak używać

1. Zamknij aplikację HiLighting w telefonie, bo taśma łączy się tylko z jednym urządzeniem naraz.
2. Otwórz stronę w **Chrome** lub **Edge** (Windows, macOS, Android).
3. Kliknij **Połącz z taśmą** i wybierz urządzenie z listy, np. o nazwie `L7161`.

Nie działa w Firefoksie ani Safari, a na iPhonie żadna przeglądarka nie obsługuje Web Bluetooth.

**Błąd „Web Bluetooth API globally disabled”:** włącz flagę w przeglądarce i uruchom ją ponownie.
- Brave: `brave://flags/#brave-web-bluetooth-api`
- Chrome/Edge na Linuksie: `chrome://flags/#enable-experimental-web-platform-features`

## Ograniczenia

- Zwykła taśma RGB świeci całą długością jednym kolorem, więc gradientu wzdłuż diod nie da się na niej zrobić.
- Płynne przejścia są liczone w przeglądarce, więc działają tylko przy otwartej i widocznej karcie.

## Protokół

Sterownik udostępnia serwis Nordic UART (`6e400001-b5a3-f393-e0a9-e50e24dcca9e`); komendy są zapisywane do charakterystyki `6e400002-…`.

| Funkcja | Bajty (hex) |
|---|---|
| Włącz / wyłącz | `55 01 02 01` / `55 01 02 00` |
| Kolor RGB | `55 07 01 RR GG BB` |
| Jasność (1–15) | `55 03 01 FF NN` |
| Efekt (0–9) | `55 04 01 NN` |
| Prędkość efektu (0–255) | `55 04 04 SS` |

Protokół rozpracował [8none1/hilighting_homeassistant](https://github.com/8none1/hilighting_homeassistant). Dziękujemy!

## Licencja

MIT
