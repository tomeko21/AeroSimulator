# AeroSimulator

**Konsolowy symulator lotu i awarii kaskadowych samolotu**, napisany w C# (.NET).
Projekt łączy paradygmat obiektowy (OOP) z elementami paradygmatu funkcyjnego (FP) — architektura domenowa jest w pełni obiektowa, natomiast warstwa obliczeniowa, komunikacyjna i analityczna wykorzystuje niemutowalne dane, funkcje czyste, monady i deklaratywne potoki LINQ.

---

## Opis projektu

AeroSimulator to aplikacja konsolowa symulująca lot samolotu w czasie rzeczywistym. Użytkownik wybiera model samolotu, trasę i poziom trudności, a następnie steruje parametrami lotu — przepustnicą, pochyleniem, kursem, autopilotem, podwoziem, klapami oraz systemami pokładowymi.

Projekt nie ogranicza się do prostego przemieszczania obiektu po ekranie — modeluje zależności między systemami samolotu: czujnikami, paliwem, silnikami, hydrauliką, pogodą i losowymi anomaliami.

Kluczową cechą symulatora jest **system awarii kaskadowych** — pojedyncze zdarzenie może wywołać łańcuch dalszych skutków, np.:

> `bird strike` → pożar silnika → uszkodzenie skrzydła → asymetryczne znoszenie → utrata kontroli

### Dlaczego ten projekt jest ciekawy?

Domena lotnicza wymusza naturalny podział odpowiedzialności na wiele niezależnie testowalnych podsystemów: fizykę lotu, awionikę, czujniki, sterowanie, logikę zdarzeń losowych oraz interfejs tekstowy. Jest też na tyle bogata regułowo (fazy lotu, procedury awaryjne, ograniczenia prędkości), że dała realną przestrzeń do zaprojektowania hierarchii stanów i strategii bez sztucznego rozszerzania zakresu projektu.

Nowością wniesioną przez implementację jest połączenie klasycznej, w pełni obiektowej maszyny stanów z funkcyjną warstwą raportowania zdarzeń (deklaratywna agregacja LINQ nad niemutowalnym dziennikiem zdarzeń) oraz autorska, minimalistyczna monada `Option<T>` używana konsekwentnie w całej warstwie czujników zamiast tradycyjnych wartości sentinel czy wyjątków.

---

## Funkcjonalności

- Konfigurowalny model samolotu na podstawie presetu i trasy (`AircraftFactory`)
- Pętla symulacji czasu rzeczywistego ze stałym krokiem `dt` (domyślnie 0.1 s)
- Zarządzanie fazami lotu poprzez maszynę stanów (10 klas implementujących `IAircraftState`: `GroundState`, `TaxiState`, `TakeOffState`, `ClimbState`, `CruiseState`, `DescentState`, `HoldingState`, `LandingState`, `EmergencyState`, `CriticalState`)
- Centralna szyna zdarzeń (`EventBus`) do bezpiecznej typowo komunikacji między podsystemami
- Kaskadowe propagowanie awarii (`CascadeHandler`) — np. wyciek hydrauliki → zacięcie podwozia
- Symulacja niedokładności pomiarowej czujników — szum proporcjonalny do trudności i stanu sprzętu, zwracany jako `Option<double>`
- Czyste, bezstanowe obliczenia autopilota (`AutopilotCalculator`)
- Mechanizm cofania akcji pilota (Undo/Redo) dla krytycznych systemów (wzorzec Command)
- Ocena jakości lądowania i statystyczny raport końcowy generowany potokami LINQ nad dziennikiem zdarzeń
- 13 typów anomalii i 6 strategii pogodowych

---

## Paradygmaty i architektura

Projekt świadomie wykorzystuje **hybrydę OOP + FP**, gdzie oba podejścia uzupełniają się, a nie kolidują:

| Warstwa | Paradygmat | Przykład |
|---|---|---|
| Model domenowy (samolot, systemy, sensory, stany, anomalie) | OOP | `Aircraft`, `EngineSystem`, `IAircraftState` |
| Komunikacja / transport zdarzeń | FP (niemutowalne rekordy) | `EventBus`, `TelemetryTickEvent` |
| Obliczenia autopilota | FP (funkcje czyste) | `AutopilotCalculator.CalculateNewPitch` |
| Bezpieczna obsługa braku wartości | FP (monada) | `Option<T>` |
| Analiza i raportowanie | FP (leniwe potoki LINQ) | `StatisticsHandler` |
| Sterowanie z klawiatury / historia akcji | OOP + FP (lambdy) | `IFlightCommand`, `CommandHistory` |

### Zastosowane wzorce projektowe

- **State** — fazy lotu (`IAircraftState`)
- **Strategy** — pogoda (`IWeatherStrategy`) i anomalie (`IAnomaly`)
- **Observer** — szyna zdarzeń (`EventBus`)
- **Command** — akcje pilota z możliwością cofania (`IFlightCommand`, `CommandHistory`)
- **Factory** — tworzenie samolotu, pogody i anomalii
- **Singleton** — `EventBus.Instance`
- **MVC** — separacja modelu domenowego (`Core`), kontrolerów (`Controllers`) i widoków (`Views`)

Architektura respektuje zasady **SOLID** — m.in. otwartość na rozszerzenia (dodanie nowej anomalii, strategii pogodowej czy fazy lotu nie wymaga modyfikacji istniejącego kodu kontrolerów).

---

## Struktura projektu

```
AeroSimulator/
├── Controllers/        # Pętla symulacji, wejście użytkownika, zarządzanie anomaliami
├── Core/
│   ├── Aircraft/        # Model samolotu, dane lotu, sensory, systemy pokładowe
│   ├── Commands/        # Komendy sterowania + historia undo
│   ├── Common/          # Option<T> i inne typy pomocnicze
│   ├── Events/          # EventBus, zdarzenia i ich handlery
│   ├── States/          # Fazy lotu (State Pattern)
│   └── Strategies/      # Anomalie i strategie pogodowe
├── Infrastructure/      # Fabryki, konfiguracja, logger
├── Views/               # Dashboard konsolowy, kamera, ekrany
└── Program.cs           # Punkt wejścia aplikacji
```

---

## Technologie

| Technologia | Rola |
|---|---|
| C# / .NET | Język i platforma uruchomieniowa |
| xUnit | Testy jednostkowe i integracyjne |
| FluentAssertions | Czytelniejsze asercje w testach |
| Konsola systemowa | Interfejs użytkownika i dashboard |

---

## Testowanie

Projekt zawiera testy jednostkowe i integracyjne (xUnit + FluentAssertions), obejmujące m.in.:

- poprawność przejść między fazami lotu (maszyna stanów),
- działanie czystych funkcji autopilota (determinizm, brak efektów ubocznych),
- potoki LINQ w module statystyk (filtrowanie, agregacja, brak mutacji stanu),
- reakcję anomalii i systemu kaskadowych awarii.

Pokrycie testami warstwy logiki domenowej (`Core`) szacowane jest na ok. **70–80%**. Warstwa prezentacji (`Views`) oraz punkt wejścia aplikacji są testowane manualnie.

---

## Uruchomienie

```bash
dotnet build
dotnet run --project AeroSimulator
```

Testy:

```bash
dotnet test
```

---

## Mój wkład w projekt

Ten projekt był realizowany zespołowo w ramach zajęć akademickich. Poniżej opisuję zakres, za który osobiście odpowiadałem:

- **Rola integratora projektu** — koordynacja pracy zespołu, code review i decyzje o scalaniu zmian w repozytorium.
- **Implementacja centralnych, integrujących komponentów systemu**:
  - `Aircraft` — główna klasa domenowa (fasada delegująca do bieżącego stanu lotu),
  - `FlightController` — główna pętla symulacji,
  - `FlightData` / `AircraftConfig` — model danych lotu i konfiguracji.
- **Komponenty spajające podsystemy**:
  - `AnomalyEngine` — cykl życia anomalii,
  - `CascadeHandler` — logika rozprzestrzeniania się kaskadowych uszkodzeń między modułami,
  - `InputHandler` — tłumaczenie akcji gracza na obiekty komend.
- **Warstwa prezentacji spinająca całość aplikacji**: `Program.cs` jako punkt kompozycji oraz ekrany `StartupScreen`, `ConsoleDashboardView`, `CameraView`, `FlightReportView`, `BlackBoxReadoutView`.
- **Refaktoryzacja i porządkowanie kodu** — ujednolicenie konwencji nazewniczych i struktury katalogów po scaleniu pracy całego zespołu.

### Zaimplementowane koncepty paradygmatu

- Wzorzec **State** w czystej, w pełni polimorficznej formie — `Aircraft.TransitionTo()` nie zawiera żadnej instrukcji warunkowej zależnej od fazy lotu; cała logika przejść jest rozproszona w klasach stanów.
- Wzorzec **Facade / agregat** — `Aircraft` jako centralny obiekt domenowy, do którego delegują wszystkie podsystemy (silniki, paliwo, czujniki, autopilot).
- Wzorzec **Observer / Publish–Subscribe** jako mechanizm rozprzestrzeniania kaskad uszkodzeń, odseparowujący logikę fizyki uszkodzeń od logiki wykrywania anomalii.
- Organizacja kodu zgodna z zasadami OOP (warstwy, jednoznaczna odpowiedzialność klas).

---

## Możliwe rozszerzenia

1. Dokładniejszy model aerodynamiczny (masa, siła nośna, opór, kąt natarcia, konfiguracja klap).
2. Zapis i odtwarzanie lotu na podstawie danych z czarnej skrzynki.
3. Graficzny interfejs użytkownika zamiast konsoli.
4. Edytor scenariuszy awaryjnych i tras lotu.
5. Rozbudowane testy end-to-end i pełny raport pokrycia kodu.

---

## Źródła / literatura

- Microsoft Learn — C# documentation
- Microsoft Learn — .NET documentation
- xUnit documentation
- Gamma E., Helm R., Johnson R., Vlissides J., *Design Patterns: Elements of Reusable Object-Oriented Software*
- Martin R. C., *Clean Architecture*