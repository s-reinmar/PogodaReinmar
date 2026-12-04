# PogodaReinmar

Hybrydowa aplikacja pogodowa dla systemu Android napisana w **Kotlin** i **Jetpack Compose** (Material Design 3). Dla lokalizacji w Polsce łączy oficjalne pomiary naziemne oraz ostrzeżenia meteorologiczne **IMGW-PIB** z globalnymi prognozami i wyszukiwarką miast **Open-Meteo**, a dla lokalizacji zagranicznych automatycznie przełącza się na **Open-Meteo**.

---

## Migawki z programu

| Ekran główny (dzień) | Alerty IMGW i Bento Grid | Centrum Ulubionych i Alertów (Hub) |
| :---: | :---: | :---: |
| ![Ekran główny PogodaReinmar](docs/screenshots/screen_main_day.jpg) | ![Alerty IMGW i Bento Grid](docs/screenshots/screen_alerts_bento.jpg) | ![Panel Hub — Alerty IMGW](docs/screenshots/screen_hub_alerts.jpg) |

---

## Główne funkcje (FEATURES)

- **Hybrydowe źródło danych (IMGW-PIB + Open-Meteo):** równoległe pobieranie pomiarów ze stacji synoptycznych w Polsce (katalog 62 stacji dopasowywany odległością Haversine) oraz prognoz globalnych.
- **Ostrzeżenia meteorologiczne IMGW-PIB:** automatyczne filtrowanie po kodzie województwa TERYT, rozwijane banery alertów (stopnie 1–3), monitoring ulubionych polskich miast oraz powiadomienia systemowe Androida (`POST_NOTIFICATIONS`) z filtrem progu zagrożenia i deduplikacją.
- **Prognoza 24h i 7-dniowa:** przewijana oś godzinowa oraz tygodniowa lista z paskiem zakresu temperatur.
- **Siatka Bento Grid (6 kafelków):** Wiatr (prędkość i kompas), Ciśnienie, Wilgotność, Opad dobowy, Indeks UV oraz Wschód i zachód słońca na łuku solarnym (`Canvas`).
- **Ulubione miasta i wyszukiwarka globalna:** szybkie przełączanie przypiętych miast z DataStore oraz wyszukiwanie dowolnych miejscowości na świecie z mechanizmem debounce (`300 ms`).
- **Lokalizacja GPS i wielojęzyczność:** obsługa `FusedLocationProviderClient` z fallbackiem na Warszawę oraz zmiana języka w locie (**PL / EN / DE**).
- **Dynamiczne tło atmosferyczne i układ adaptacyjny:** gradient nieba reagujący na pogodę oraz porę dnia/nocy, układ 2- lub 3-kolumnowy (`>= 600 dp`).

> **Pełna instrukcja obsługi i szczegółowy opis wszystkich funkcji znajdują się w pliku [feature.md](feature.md).**

---

## Stos technologiczny i architektura

- **Architektura:** Clean Architecture + MVVM (`ViewModel`, `StateFlow`, `collectAsStateWithLifecycle`)
- **UI:** Jetpack Compose, Material Design 3, Edge-to-Edge, lokalne fonty (`Outfit`, `Plus Jakarta Sans`, `JetBrains Mono`)
- **Sieć i dane:** Retrofit `2.12.0`, OkHttp `4.10.0`, `kotlinx.serialization`, Jetpack DataStore Preferences
- **Lokalizacja i testy:** Google Play Services Location, JUnit 4, `kotlinx-coroutines-test`, Robolectric `4.16.1`
- **Publiczne API (bez kluczy):** `danepubliczne.imgw.pl`, `api.open-meteo.com`, `geocoding-api.open-meteo.com`

### Budowanie i testy

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

*(W środowiskach bez wrappera użyj bezpośrednio `gradle :app:assembleDebug` oraz `gradle :app:testDebugUnitTest`.)*

---

## Licencja

Projekt jest udostępniany na warunkach licencji **GNU General Public License v3.0 (GNU GPLv3)** — pełna treść znajduje się w pliku [LICENSE](LICENSE).
