# Instrukcja użytkownika i dokumentacja funkcji — PogodaReinmar

**PogodaReinmar** to aplikacja pogodowa dla systemu Android łącząca oficjalne pomiary naziemne i ostrzeżenia meteorologiczne **IMGW-PIB** (dla Polski) z globalnymi prognozami oraz geokodowaniem **Open-Meteo** (dla Polski i całego świata).

---

## Spis treści
1. [Pierwsze uruchomienie i uprawnienia](#1-pierwsze-uruchomienie-i-uprawnienia)
2. [Pasek górny i sterowanie](#2-pasek-górny-i-sterowanie)
3. [Wyszukiwarka miejscowości na świecie](#3-wyszukiwarka-miejscowości-na-świecie)
4. [Ulubione miasta](#4-ulubione-miasta)
5. [Ostrzeżenia meteorologiczne IMGW-PIB i powiadomienia](#5-ostrzeżenia-meteorologiczne-imgw-pib-i-powiadomienia)
6. [Ekran główny — sekcja Hero i źródła danych](#6-ekran-główny--sekcja-hero-i-źródła-danych)
7. [Prognoza godzinowa (24h) i 7-dniowa](#7-prognoza-godzinowa-24h-i-7-dniowa)
8. [Szczegóły pomiarów — siatka Bento Grid](#8-szczegóły-pomiarów--siatka-bento-grid)
9. [Zmiana języka aplikacji (PL / EN / DE)](#9-zmiana-języka-aplikacji-pl--en--de)
10. [Dynamiczna oprawa wizualna i układ adaptacyjny](#10-dynamiczna-oprawa-wizualna-i-układ-adaptacyjny)
11. [Rozwiązywanie problemów i stany błędów](#11-rozwiązywanie-problemów-i-stany-błędów)

---

## 1. Pierwsze uruchomienie i uprawnienia

Po uruchomieniu aplikacji **PogodaReinmar**:
1. **Lokalizacja GPS:** Aplikacja sprawdza, czy ma nadane uprawnienia `ACCESS_FINE_LOCATION` lub `ACCESS_COARSE_LOCATION`. Jeśli nie, wyświetla systemowe okno z prośbą o dostęp do lokalizacji.
   - **Zgoda na lokalizację:** Aplikacja pobiera bieżącą pozycję za pomocą `FusedLocationProviderClient` (z fallbackiem do `LocationManager`), ustala nazwę miejscowości przez `Geocoder` i automatycznie ładuje pogodę.
   - **Odmowa lub brak sygnału GPS:** Aplikacja przechodzi na lokalizację domyślną — **Warszawa** (`52.2297°N, 21.0122°E`) — i wyświetla u góry ekranu baner informacyjny z przyciskiem **Włącz GPS** (lub **Ustawienia**, gdy usługi lokalizacji w Androidzie są całkowicie wyłączone).
2. **Powiadomienia (Android 13+ / API 33+):** Uprawnienie `POST_NOTIFICATIONS` jest wymagane wyłącznie wtedy, gdy użytkownik chce otrzymywać powiadomienia systemowe o aktywnych alertach IMGW-PIB.

---

## 2. Pasek górny i sterowanie

W górnej części ekranu znajduje się belka z nazwą aplikacji **PogodaReinmar** oraz czterema przyciskami funkcyjnymi:

| Przycisk | Ikona | Funkcja |
|---|---|---|
| **Centrum Ulubionych i Alertów (Hub)** | Dzwonek + gwiazdka (lub licznik alertów) | Otwiera i zamyka panel **Hub** z zakładkami *Ulubione* oraz *Alerty IMGW*. Jeśli istnieją aktywne alerty dla monitorowanych miast, wyświetla plakietkę z liczbą ostrzeżeń (pomarańczową lub czerwoną dla 3. stopnia) i otwiera od razu zakładkę *Alerty IMGW*. |
| **Wybór języka** | Ikona tłumaczenia + kod (`PL` / `EN` / `DE`) | Rozwija wbudowany pasek zmiany języka interfejsu, opisów zjawisk, dat oraz wyników wyszukiwania. |
| **Lokalizacja GPS** | Celownik (`MyLocation`) | Pobiera bieżącą pozycję GPS i przełącza na nią dashboard pogodowy (lub prosi o uprawnienia lokalizacyjne). |
| **Odśwież** | Strzałka odświeżania | Ręcznie pobiera najświeższe pomiary ze stacji IMGW-PIB, prognozę Open-Meteo oraz aktualne ostrzeżenia IMGW dla wybranego miejsca. |

---

## 3. Wyszukiwarka miejscowości na świecie

Bezpośrednio pod paskiem górnym znajduje się pole tekstowe **„Szukaj miasta na świecie…”**:
- Wpisanie co najmniej **2 znaków** uruchamia wyszukiwanie w usłudze **Open-Meteo Geocoding API** z opóźnieniem typu *debounce* (`300 ms`), co ogranicza zbędne zapytania sieciowe podczas pisania.
- Lista podpowiedzi pokazuje do **6 wyników** w aktualnie wybranym języku (`PL`, `EN` lub `DE`) wraz z regionem, krajem, współrzędnymi geograficznymi oraz plakietką źródła danych:
  - **IMGW** — miejscowości w Polsce (hybrydowe dane IMGW-PIB + Open-Meteo),
  - **Open-Meteo** — miejscowości zagraniczne.
- Przy każdym wyniku znajduje się ikona **gwiazdki**, która pozwala przypiąć miasto do ulubionych bez konieczności jego wcześniejszego otwierania.
- Przycisk **X** po prawej stronie pola czyści frazę i zamyka listę podpowiedzi.

---

## 4. Ulubione miasta

Aplikacja pozwala zapisać dowolną liczbę miast z Polski i ze świata. Lista jest trwale przechowywana lokalnie w **Jetpack DataStore Preferences**.

### Sposoby dodawania i usuwania ulubionych:
- **Ikona gwiazdki** w prawym górnym rogu głównej karty **Hero** (przypina lub odpina aktualnie oglądane miasto).
- **Ikona gwiazdki** bezpośrednio na liście podpowiedzi wyszukiwarki.
- **Przycisk „Dodaj [Miasto] do ulubionych”** w zakładce *Ulubione* panelu **Hub** lub na końcu paska szybkiego wyboru.
- **Przycisk X** na kafelku miasta w pasku ulubionych lub w panelu **Hub**.

### Pasek szybkiego przełączania ulubionych:
- Pojawia się automatycznie pod wyszukiwarką, gdy zapisane jest co najmniej jedno miasto i lista podpowiedzi wyszukiwania jest zamknięta.
- Jedno kliknięcie kafelka natychmiast przełącza pogodę na wybraną miejscowość.
- Dla miast zagranicznych wyświetla kod kraju (np. `JP`, `DE`).
- Dla polskich miast z aktywnym ostrzeżeniem IMGW spełniającym próg zagrożenia zmienia kolor gwiazdki i obramowania na kolor odpowiadający najwyższemu stopniowi alertu.

---

## 5. Ostrzeżenia meteorologiczne IMGW-PIB i powiadomienia

Dla lokalizacji w Polsce aplikacja automatycznie pobiera i analizuje komunikaty z oficjalnego kanału **IMGW-PIB** (`api/data/warningsmeteo`).

### Dopasowanie terytorialne (TERYT):
- Ostrzeżenia są filtrowane na podstawie 2-cyfrowego kodu województwa **TERYT** (z danych geokodowania lub najbliższej z 62 stacji synoptycznych IMGW z wbudowanego katalogu).

### Banery ostrzeżeń na ekranie:
- **Ostrzeżenie dla bieżącego miasta:** karta z nazwą zjawiska, stopniem zagrożenia (**Stopień 1** — żółty, **Stopień 2** — pomarańczowy, **Stopień 3** — czerwony), prawdopodobieństwem wystąpienia (`%`) i czasem obowiązywania. Kliknięcie banera rozwija pełny opis, komentarz synoptyka oraz nazwę biura prognoz.
- **Alerty w ulubionych miastach:** jeśli w innym przypiętym polskim mieście obowiązuje ostrzeżenie IMGW, wyświetlany jest osobny zbiorczy baner z możliwością przejścia do zagrożonego miasta jednym kliknięciem.

### Ustawienia alertów w panelu Hub (zakładka *Alerty IMGW*):
1. **Karta statusu IMGW i przycisk „Sprawdź alerty IMGW”:** pokazuje liczbę aktywnych alertów w monitorowanych miastach i w całej Polsce, godzinę ostatniego sprawdzenia oraz pozwala wymusić natychmiastowe pobranie alertów z sieci.
2. **Baner ostrzeżeń na ekranie:** włącza lub wyłącza wyświetlanie kart ostrzeżeń na dashboardzie.
3. **Powiadomienia systemowe:** włącza lub wyłącza wysyłanie systemowych powiadomień Androida (kanał `imgw_weather_alerts`, wysoki priorytet, wibracje, styl `BigTextStyle` z pełnym opisem ostrzeżenia). W przypadku braku zgody `POST_NOTIFICATIONS` wyświetla link do ustawień aplikacji.
4. **Monitoruj ulubione miasta (PL):** obejmuje sprawdzaniem alertów i powiadomieniami wszystkie zapisane polskie miasta, nie tylko aktualnie wybrane.
5. **Minimalny stopień zagrożenia:** filtr progu alertów:
   - `Stopień 1+` (wszystkie ostrzeżenia),
   - `Stopień 2+` (umiarkowane i najwyższe),
   - `Tylko 3` (wyłącznie najwyższy stopień zagrożenia).

> **Deduplikacja powiadomień:** aplikacja zapamiętuje identyfikatory już ogłoszonych alertów w DataStore (historia ostatnich 64 wpisów), aby nie powtarzać tego samego powiadomienia przy każdym odświeżeniu, chyba że użytkownik ręcznie kliknie **„Sprawdź alerty IMGW”**.

---

## 6. Ekran główny — sekcja Hero i źródła danych

Główna karta **Hero** prezentuje podsumowanie pogody dla wybranej miejscowości:
- **Nazwa miejscowości, region i kraj** (z ikoną `MyLocation`, jeśli użyto pozycji GPS).
- **Plakietka źródła danych:**
  - w Polsce: nazwa najbliższej aktywnej stacji synoptycznej IMGW-PIB, odległość od wybranego miejsca w `km` (wyznaczona wzorem Haversine na bazie 62 stacji) oraz godzina pomiaru (np. `Pomiar: stacja IMGW Warszawa (4.2 km, godz. 14:00)`),
  - poza Polską: `Dane pogodowe: Open-Meteo (zagranica)`,
  - w razie niedostępności jednego ze źródeł: komunikat o automatycznym przełączeniu awaryjnym na drugie źródło.
- **Temperatura główna:** dla Polski priorytet ma pomiar naziemny ze stacji IMGW-PIB (z dokładnością do `0.1°`), a w przypadku braku pomiaru IMGW lub lokalizacji zagranicznej — wartość z Open-Meteo.
- **Ikona i nazwa zjawiska:** wyliczana z kodu WMO Open-Meteo i korygowana w górę, jeśli stacja IMGW rejestruje aktywny opad naziemny (`>= 0.4 mm`).
- **Pigułki informacyjne:** temperatura odczuwalna, dzienne maksimum i minimum oraz data pomiaru IMGW lub lokalna godzina miasta zagranicznego.

---

## 7. Prognoza godzinowa (24h) i 7-dniowa

### Prognoza godzinowa (24h)
- Pozioma, przewijana lista **24 kolejnych godzin** z serwisu **Open-Meteo** (liczona od bieżącej godziny w strefie czasowej wybranego miasta).
- Pierwszy kafelek (**„Teraz”**) jest wyróżniony obramowaniem w kolorze akcentu.
- Każdy kafelek zawiera: godzinę, ikonę zjawiska (z rozróżnieniem dzień/noc), temperaturę oraz prawdopodobieństwo opadów w `%`.

### Prognoza 7-dniowa
- Zestawienie kolejnych **7 dni** (`Dziś`, `Jutro`, skróty dni tygodnia oraz data `dd.MM`).
- Każdy wiersz prezentuje ikonę zjawiska, prawdopodobieństwo opadów (gdy `>= 10%`), temperaturę minimalną, kolorowy **pasek zakresu termicznego** (od błękitu mrozu przez zieleń po pomarańcz upału, skalowany względem całego tygodnia) oraz temperaturę maksymalną.

---

## 8. Szczegóły pomiarów — siatka Bento Grid

Sekcja **Szczegóły pomiarów** grupuje 6 kafelków telemetrycznych (w Polsce wartości wiatru, ciśnienia, wilgotności i opadu pochodzą w pierwszej kolejności z **IMGW-PIB**, a w razie braku lub za granicą z **Open-Meteo**):

1. **Wiatr:** prędkość w `km/h` oraz `m/s`, nazwa i skrót kierunku (`N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`) wraz z grafiką kompasu kierunkowego.
2. **Ciśnienie:** wartość w `hPa`, pasek zakresu (`965–1050 hPa`) oraz ocena (`Niskie` `< 1000`, `W normie` `1000–1020`, `Wysokie` `> 1020`).
3. **Wilgotność:** wartość w `%`, pasek postępu oraz ocena komfortu (`Suche powietrze`, `Komfortowa`, `Wilgotno`, `Bardzo wilgotno`).
4. **Opad dobowy:** ilość opadu w `mm`, klasyfikacja intensywności (`Bez opadów`, `Słaby`, `Umiarkowany`, `Intensywny`) oraz etykieta informująca, czy pomiar pochodzi z sumy dobowej IMGW-PIB czy bieżącego opadu Open-Meteo.
5. **Indeks UV:** maksymalny dzienny indeks UV z Open-Meteo, wielobarwna skala ryzyka (`0–11+`), klasyfikacja (`Niski`, `Umiarkowany`, `Wysoki`, `Bardzo wysoki`, `Ekstremalny`) oraz ikona ostrzegawcza dla `UV >= 6.0`.
6. **Wschód i zachód:** rysowany w `Canvas` paraboliczny łuk ruchu słońca nad linią horyzontu, znacznik bieżącej pozycji słońca w ciągu dnia oraz godziny wschodu i zachodu w lokalnej strefie czasowej.

---

## 9. Zmiana języka aplikacji (PL / EN / DE)

Aplikacja wspiera trzy języki: **Polski (`PL`)**, **English (`EN`)** oraz **Deutsch (`DE`)**.
- Przełączenie języka z paska górnego działa natychmiast bez restartu aktywności i jest zapisywane w DataStore.
- Zmiana języka aktualizuje: etykiety interfejsu, opisy warunków pogodowych, skróty dni tygodnia, kierunki wiatru, nazwę domyślnej Warszawy oraz zapytania geokodowania w wyszukiwarce i odwrotnego geokodowania aktywnego miasta.

---

## 10. Dynamiczna oprawa wizualna i układ adaptacyjny

- **Tło atmosferyczne:** płynnie animowany gradient nieba reagujący na porę dnia/nocy (obliczaną na podstawie wschodu i zachodu słońca w strefie czasowej miasta) oraz aktualne zjawisko pogodowe (np. słoneczny dzień, pochmurny dzień, deszcz/burza, śnieg, gwiaździsta bezchmurna noc).
- **Styl Glassmorphism (Material 3):** półprzezroczyste karty z subtelnym obramowaniem, lokalnymi fontami `Outfit`, `Plus Jakarta Sans` i `JetBrains Mono` oraz dedykowanymi ikonami `.webp`.
- **Układ adaptacyjny:** na smartfonach siatka szczegółów ma **2 kolumny**, a na tabletach i urządzeniach składanych (`szerokość >= 600 dp`) przełącza się automatycznie na **3 kolumny** z ograniczoną maksymalną szerokością dashboardu (`840 dp`) dla zachowania czytelności.

---

## 11. Rozwiązywanie problemów i stany błędów

- **Ekran ładowania (Shimmer):** podczas pobierania danych dla nowej lokalizacji wyświetlane są animowane szkielety kart.
- **Częściowa awaria jednego serwisu:** jeśli IMGW-PIB nie odpowiada, aplikacja prezentuje dane z Open-Meteo i oznacza to komunikatem na karcie Hero (i odwrotnie, jeśli nie odpowiada Open-Meteo w Polsce, prezentuje pomiary IMGW).
- **Brak połączenia z internetem (awaria obu źródeł):** wyświetlana jest karta błędu z przyciskiem **„Spróbuj ponownie”**.
- **Brak zgody na GPS lub powiadomienia:** odpowiednie banery i wiersze w panelu Hub zawierają bezpośrednie skróty do włączenia GPS lub ustawień systemowych aplikacji.
