# Sterownik ogrzewania podłogowego

**ESP32-S3 N16R8 · 16 wyjść · Android · Home Assistant**

Sterownik pobiera temperatury z czujników w Home Assistancie i sam decyduje, które obwody otworzyć. Nastawy zmienisz na ekranie dotykowym, w aplikacji Ogrzewanie lub na pulpicie Home Assistanta. Telefon może być wyłączony.

[**Web Flasher — instalacja przez USB**](https://www.oze4home.pl/ogrzewanie#projectInstaller) · [Instrukcja 3D](https://www.oze4home.pl/ogrzewanie#polaczenia) · [Schemat do druku, PDF](https://www.oze4home.pl/assets/ogrzewanie/polaczenia-N16R8.pdf)

[![Wizualizacja sterownika OZE4HOME](https://www.oze4home.pl/assets/ogrzewanie/sterownik.png)](https://www.oze4home.pl/ogrzewanie#galeria)

## Co się dzieje, gdy w pokoju robi się chłodniej?

Przy progach 20 i 21°C tryb Auto otworzy obwód przy 20°C lub mniej. Przy 21°C lub więcej zamknie go. Między progami zachowa poprzedni stan. Jeden przekaźnik można przypisać do kotła. Wtedy pozostaje 15 obwodów grzewczych.

Po otwarciu obwodu sterownik odczekuje ustawiony czas i może wysłać żądanie grzania. Płomyk informuje o sygnale sterownika. Stan palnika sprawdzisz na kotle.

## Połączenia prototypu

[Pełna tabela z polami do odhaczania](https://www.oze4home.pl/ogrzewanie#rozpiska) · [Zdjęcia montażu](https://www.oze4home.pl/ogrzewanie#galeria)

Przed montażem odłącz USB i zasilacze. Numery GPIO odczytaj z nadruków na swojej wersji płytki. Opis obejmuje część niskonapięciową. Testy wykonuj bez kotła, obciążeń i napięcia sieciowego.

| Element | Wyprowadzenia | Połączenie w prototypie |
|---|---|---|
| ILI9488 | CS, RST, D/C | GPIO10, GPIO17, GPIO16 |
| Ekran i dotyk | SDI oraz TDI | GPIO11 |
| Ekran i dotyk | SCK oraz TCK | GPIO12 |
| XPT2046 | TCS | GPIO14 |
| XPT2046 | TDO | Przez dzielnik do GPIO13, zgodnie ze schematem PDF |
| Ekran | SDO, PEN | Wolne |
| PCF8575 | VCC, GND, SDA, SCL | 3V3, GND, GPIO8, GPIO9 |
| PCF8575 | A0, A1, A2 | Stan niski, adres 0x20 |
| Moduły HW-281 | VCC obok IN8, GND obok IN1 | 5 V i wspólna masa. Zworka VCC–JD-VCC założona |

Sprawdź napięcie zasilania ekranu i podświetlenia oraz zgodność wejść przekaźników z logiką 3,3 V. Nie podawaj 5 V na GPIO. Dopasowanie TDO zależy od wersji dotyku.

| Wejście | Moduł A · PCF8575 | Moduł B · PCF8575 |
|---|---|---|
| IN1 | P00 · kanał 1 | P10 · kanał 9 |
| IN2 | P01 · kanał 2 | P11 · kanał 10 |
| IN3 | P02 · kanał 3 | P12 · kanał 11 |
| IN4 | P03 · kanał 4 | P13 · kanał 12 |
| IN5 | P04 · kanał 5 | P14 · kanał 13 |
| IN6 | P05 · kanał 6 | P15 · kanał 14 |
| IN7 | P06 · kanał 7 | P16 · kanał 15 |
| IN8 | P07 · kanał 8 | P17 · kanał 16 |

## Pierwsze uruchomienie

1. Sprawdź wariant ESP32-S3-WROOM-1 N16R8. W przeglądarce Chrome lub Edge na komputerze otwórz instalator OZE4HOME i zaloguj się. Pierwsza instalacja może usunąć ustawienia płytki.
2. Połącz sterownik z Wi-Fi. W trybie STOP sprawdź przypisania przekaźników.
3. W zakładce MQTT skonfiguruj adres, port i token Home Assistanta. Dla każdego pokoju wklej identyfikator encji temperatury. Wybierz **Sprawdź odczyt**, a następnie zapisz pokój. [Instrukcja konfiguracji](https://www.oze4home.pl/ogrzewanie#home-assistant)
4. Włącz MQTT Discovery, aby obsługiwać termostaty i kocioł z Home Assistanta. Jeśli Home Assistant stale zwraca tę samą liczbę, sprawdź również datę raportu czujnika.

## Ogrzewanie na Androidzie

<p><img src="https://www.oze4home.pl/assets/ogrzewanie/pokoje.png" width="210" alt="Temperatury pomieszczeń"> <img src="https://www.oze4home.pl/assets/ogrzewanie/termostat-ciemny.png" width="210" alt="Termostat pokoju"> <img src="https://www.oze4home.pl/assets/ogrzewanie/kociol.png" width="210" alt="Sterowanie kotłem"></p>

[Zobacz aplikację](https://www.oze4home.pl/ogrzewanie#aplikacja) · [Dostęp poza domem przez Tailscale](https://www.oze4home.pl/ogrzewanie#tailscale)

Aplikacja łączy się bezpośrednio ze sterownikiem. Nie wystawiaj jego panelu HTTP do internetu. Przy dostępie zdalnym ogranicz trasę i uprawnienia do zaufanych urządzeń.

[Warunki korzystania](LICENCJA.md) · [Wszystkie projekty](../README.md)
