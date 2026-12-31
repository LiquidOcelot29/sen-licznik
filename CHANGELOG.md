# SEN — licznik punktów

Historia zmian aplikacji. Wersje są podane w kolejności od najnowszej do najstarszej. Daty wcześniejszych wydań nie były zapisywane w kodzie; ich numerację odtworzono na podstawie przebiegu prac.

## v4 — 2026-12-31 · 22:00:46 CET

### Zmiany
- Dodano na początku pliku HTML komentarz z numerem wersji, datą i godziną ostatniej modyfikacji (strefa Europe/Warsaw) oraz nazwą pliku changelogu.
- Usunięto pozostały skrypt i style integracji z platformą, w tym odwołania do Meta Platforms w kodzie strony.
- Zastosowano standardową zmienną CSS obsługującą bezpieczny margines ekranu.
- Usunięto przycisk eksportu do CSV, funkcję eksportu i powiązane style.
- Dodano osobny changelog.

### Zgodność
- Zachowano wszystkie trzy zakładki, wykresy i statystyki.
- Zachowano format danych i klucz localStorage (`licznik-gry-local-v1`), bez migracji i resetowania zapisanych rozgrywek.
- Zachowano oryginalną grafikę nagłówka wraz z jej metadanymi pochodzenia (C2PA).
- Bez zmian w zasadach gry i obliczaniu punktacji.

## v3 — Statystyki i historia

### Dodano
- Trzy zakładki: Rozgrywka, Historia, Statystyki.
- Wykres liniowy sumy punktów po kolejnych rundach wraz z linią limitu.
- Wykres liniowy zmian pozycji wszystkich graczy, z uwzględnieniem remisów.
- Wykres słupkowy punktów w poszczególnych rundach, także ujemnych.
- Wybór rundy do porównania wyników oraz włączanie/wyłączanie graczy na wykresach.
- Statystyki ogólne: liczba rund, zmiany lidera, lider, przewaga, łączna punktacja, średnia, największy awans i najbardziej wyrównany moment gry.
- Statystyki indywidualne: pozycja, średnia, najlepsza i najgorsza runda, wygrane rundy, prowadzenie i serie prowadzenia.
- Eksport danych do CSV (usunięty w v4).

### Zmieniono
- Rozdzielono rozgrywkę, historię i statystyki na osobne widoki.
- Usunięto link do instrukcji Sen Rulebook.
- Zmieniono tytuł karty na „Sen — licznik punktów”.
- Usunięto zbędne skrypty integracji z platformą.
- Zachowano zgodność z lokalnymi zapisami v2.

## v2 — Lokalny zapis rozgrywki

### Zmieniono
- Zastąpiono zapis przez serwerowe API zapisem w localStorage, aby aplikacja mogła działać na GitHub Pages.
- Dodano automatyczne odtwarzanie stanu gry po odświeżeniu strony lub ponownym otwarciu przeglądarki.
- Zapisy każdego urządzenia i przeglądarki są niezależne.
- Umożliwiono zachowanie wyników aż do świadomego rozpoczęcia nowej gry.
- Zachowano dotychczasowe funkcje i wygląd.

## v1 — Wersja początkowa

### Dodano
- Licznik punktów do gry karcianej Sen dla 2–6 graczy.
- Wprowadzanie nazw graczy i własnego lub predefiniowanego limitu punktów.
- Wprowadzanie punktów po każdej rundzie i automatyczne sumowanie.
- Oznaczanie lidera (najmniejsza suma punktów), historię rund oraz możliwość ich usuwania.
- Podsumowanie końcowe rozgrywki i możliwość kontynuacji.
- Rozpoczęcie gry od zera lub z tymi samymi graczami.
- Responsywny wygląd dostosowany do telefonu i komputera.

### Ograniczenia
- Pierwotny plik używał serwerowego API zapisu, które nie działało na statycznym hostingu GitHub Pages; po odświeżeniu wyniki znikały. Problem naprawiono w v2.
