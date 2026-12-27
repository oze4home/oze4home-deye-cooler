# MeteOze4Home 4.9

**Odbiornik stacji pogodowych · 433 lub 868 MHz · Android · MQTT**

Odbiornik przechwytuje pomiary zgodnej stacji radiowej i pokazuje je w lokalnym panelu WWW oraz aplikacji na Androida. Gdy w zasięgu jest kilka stacji, wybierz jedną. Odbiornik zapamięta wybór.

[**Web Flasher — wybierz płytkę**](https://www.oze4home.pl/meteoze4home#projectInstaller) · [Pierwsze uruchomienie](https://www.oze4home.pl/meteoze4home#instrukcja) · [Aplikacja Android](https://www.oze4home.pl/meteoze4home#pliki)

![Panel lokalnej stacji pogodowej MeteOze4Home](https://www.oze4home.pl/assets/meteoze-studio-v1-1280.webp)

## Wybierz odpowiedni odbiornik

Sprawdź model, rewizję płytki, pasmo i protokół stacji. Sama zgodność częstotliwości nie gwarantuje odbioru.

| Płytka | Pasmo | Układ | Wariant |
|---|---|---|---|
| LilyGO T3 V1.6.1 | 433 MHz | ESP32 | Standardowy |
| LilyGO T-Beam 1W | 868 MHz | ESP32-S3 | Standardowy |
| Heltec V4.3 R2 | 868 MHz | ESP32-S3 | Eksperymentalny, bez potwierdzenia na sprzęcie. Nie dotyczy V4 R8. |
| LilyGO T3 V1.6.1 | 868 MHz | ESP32 | Eksperymentalny, bez potwierdzenia na sprzęcie |

![Odbiorniki MeteOze4Home](https://www.oze4home.pl/assets/meteoze-receivers-v1-1280.webp)

## Od anteny do pierwszego pomiaru

1. Podłącz antenę właściwą dla pasma odbiornika, a następnie połącz płytkę z komputerem przewodem USB do transmisji danych.
2. Otwórz Web Flasher w Chrome lub Edge, zaloguj się do OZE4HOME i wybierz dokładny wariant. **Pierwsza instalacja USB usuwa dotychczasowe oprogramowanie i ustawienia.**
3. Połącz telefon z siecią Wi-Fi odbiornika. Pozostań w niej mimo komunikatu o braku internetu. W przeglądarce wpisz `http://192.168.4.1`. Dane logowania odczytaj z ekranu płytki.
4. Poczekaj na odebranie transmisji i wybierz swoją stację. Jeśli chcesz korzystać z sieci domowej, wybierz Wi-Fi 2,4 GHz w ustawieniach odbiornika. Na telefonie w tej samej sieci otwórz adres pokazany na płytce.

## Android i Home Assistant

Aplikacja na Androida 8 lub nowszego obsługuje dwa odbiorniki. Wpisz adres każdego urządzenia i dane z jego ekranu logowania. Pomiary są dostępne w sieci lokalnej lub w punkcie dostępowym odbiornika.

Po skonfigurowaniu MQTT sprawdź w Home Assistancie encje temperatury i wilgotności. Przypisz je do [karty pogodowej MeteOze4Home](https://www.oze4home.pl/meteoze4home#karta-home-assistant). Za historię pomiarów odpowiada Recorder.

![Karta pogodowa w Home Assistancie](https://www.oze4home.pl/assets/meteo-karta-ha.webp)

[Strona projektu](https://www.oze4home.pl/meteoze4home) · [Warunki korzystania](LICENCJA.md) · [Wszystkie projekty](../README.md)
