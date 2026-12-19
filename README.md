# Wyniki identyfikacji modelu glukoza–insulina

Załącznik elektroniczny do pracy inżynierskiej „Modelowanie i identyfikacja dynamiki stężenia glukozy we krwi”.

Autor: Mateusz Osełkowski  
Promotor: dr inż. Rafał Łangowski  
Politechnika Gdańska, 2026

**Strona:** https://mateuszo236.github.io/modelowanie-identyfikacja-glukozy/

Strona zawiera wszystkie próby identyfikacji wykonane w pracy. Można na niej znaleźć każdą próbę opisaną w tekście, porównać przebiegi kilku prób na jednym wykresie i sprawdzić ich parametry.

Została zrobiona z myślą o możliwości przeglądania różnych wariantów, porównywania ich ze sobą oraz ich parametrów, a także hiperparametrów i ustawień danego testu.

## Jak zbudowana jest strona

Na górze strony wybiera się wariant badań, czyli parę okresów: identyfikacji i walidacji (I · C–A, II · B–E, III · E–A).

Strona ma trzy zakładki:

- **Zestawienie wszystkich testów** – tabela wszystkich prób wybranego wariantu z wyszukiwaniem, filtrowaniem i sortowaniem. Tu zaznacza się próby do porównania.
- **Porównanie przebiegów** – przebiegi glikemii zaznaczonych prób na tle pomiarów CGM.
- **Porównanie parametrów** – dziewięć parametrów zaznaczonych prób zestawionych obok siebie.


## Jak korzystać

### Wyszukiwanie próby opisanej w pracy

Każdą próbę można znaleźć, wpisując jej numer w pole **Szukaj próby**, np. `R000300`, po wcześniejszym wybraniu wariantu, w którym była wykonana. Po kliknięciu w **Szczegóły** otworzy się okno z błędami MSE i RMSE dla identyfikacji i walidacji, zidentyfikowanymi parametrami, hiperparametrami metody, liczbą ocen funkcji celu, czasem obliczeń i warunkiem zakończenia.

### Porównanie przebiegów

Próby do porównania zaznacza się polem wyboru na początku wiersza. Przycisk **Najlepsza próba każdej metody** zaznacza próbę z najmniejszym błędem identyfikacji dla każdej metody, a **Zaznacz wyniki filtra** wszystkie próby, które zostały po filtrowaniu. Po kliknięciu w **Porównaj przebiegi** na dole strony albo w zakładkę **Porównanie przebiegów** pojawia się wykres zaznaczonych prób na tle pomiarów CGM.

Na wykresie dostępne są następujące możliwości:

- **Okres pomiarowy** przełącza między okresem identyfikacji i walidacji,
- **Zakres czasu** zawęża widok do 48, 24, 12 lub 6 godzin,
- kółko myszy przybliża wykres, a przeciągnięcie przesuwa go w czasie,
- po najechaniu kursorem widać wartości wszystkich przebiegów w danej chwili,
- **Pokaż 24 h inicjalizacji** wyświetla również pierwszą dobę okresu, a **Posiłki** zaznacza posiłki na wykresie.

Wartości MSE i RMSE pod wykresem są liczone dla całego ocenianego okresu, niezależnie od powiększenia.

### Porównanie parametrów

Po kliknięciu w **Porównaj parametry** albo w zakładkę **Porównanie parametrów** wyświetla się tabela parametrów zaznaczonych prób. Przyciski nad tabelą przełączają widok między **wartościami fizjologicznymi**, czyli parametrami w jednostkach użytych w pracy, a **skalą 0–1**, która pokazuje położenie parametru między dolną (0) a górną (1) granicą przedziału poszukiwań.


### Filtrowanie i sortowanie zestawienia

- **Metoda optymalizacji** zostawia próby jednej metody (GA, PSO, PS, GA + PS, PSO + PS).
- **Więcej filtrów** zawęża zestawienie według konfiguracji, serii badań i liczby ocen funkcji celu.
- **Miara błędu** przełącza kolumny między MSE i RMSE.
- Kliknięcie nagłówka kolumny sortuje tabelę, a ponowne kliknięcie odwraca kolejność. Po posortowaniu według błędu WAL na górze są próby, które najlepiej odwzorowały okres walidacji.

### Pobieranie danych

Każda zakładka ma przycisk **Pobierz … (CSV)**. Z zestawienia pobierane są próby widoczne po filtrowaniu, a z zakładek porównania przebiegi i parametry zaznaczonych prób.
