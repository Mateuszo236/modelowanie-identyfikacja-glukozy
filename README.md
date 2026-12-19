# Wyniki identyfikacji modelu glukoza–insulina

Załącznik elektroniczny do pracy inżynierskiej „Modelowanie i identyfikacja dynamiki stężenia glukozy we krwi”.

Autor: Mateusz Osełkowski  
Promotor: dr inż. Rafał Łangowski  
Politechnika Gdańska, 2026

**Strona:** https://mateuszo236.github.io/modelowanie-identyfikacja-glukozy/

Strona zawiera wszystkie próby identyfikacji wykonane w pracy. Można na niej znaleźć każdą próbę opisaną w tekście, porównać przebiegi kilku prób na jednym wykresie i sprawdzić ich parametry.

## Jak zbudowana jest strona

Strona ma trzy zakładki::

- **Wyniki optymalizacji** – zestawienie wszystkich prób wraz z możliwością wyboru okresu badań, filtrowanie i sortowanie oraz mozliwosc wyboru konkretnych prób do porownania przebiegu/paraemtrow

Zostala zrobiona z mysla o mozliwosci przegladania roznych wariantow proonwywania ich ze soba oraz ich parametrow. rowniez hpertaatrmotw i ustawien danego testu. 

## Pierwsze kroki

1. Na górze strony wybierz **wariant badań**. Każdy wariant to para okresów pomiarowych: pierwszy służył do identyfikacji, drugi do walidacji (I · C–A, II · B–E, III · E–A).
2. W zakładce **Wyniki optymalizacji** zaznacz próby, które chcesz porównać.
3. Przejdź do zakładki **Porównanie przebiegów** albo **Porównanie parametrów**.

Zaznaczone próby są widoczne na dole strony i zostają wybrane przy przechodzeniu między zakładkami. Przycisk „Wyczyść wybór” usuwa zaznaczenie.

## Wyniki optymalizacji

Od tej zakładki zaczyna się pracę ze stroną. Zawiera tabelę wszystkich prób wybranego wariantu, podobną do tabel wyników w pracy, ale z wyszukiwaniem, filtrowaniem i sortowaniem. Kolumna **ID** (identyfikacja) to błąd na okresie identyfikacji, a **WAL** (walidacja) na okresie walidacji.

### Wyszukiwanie, filtrowanie i sortowanie

- **Szukaj próby:** wpisz numer z pracy, np. `R000300`.
- **Metoda optymalizacji:** pokazuje tylko próby wybranej metody (GA, PSO, PS, GA + PS, PSO + PS).
- **Więcej filtrów:** zawęża wyniki według konfiguracji, serii badań lub liczby ocen funkcji celu. „Wyczyść filtry” przywraca pełną tabelę.
- **Miara błędu:** przełącza tabelę między MSE i RMSE.
- **Sortowanie:** kliknięcie nagłówka kolumny (Próba, Metoda, błąd ID, błąd WAL, Liczba ocen, Czas) sortuje tabelę według tej kolumny, a ponowne kliknięcie odwraca kolejność. Np. sortowanie po błędzie WAL pokazuje na górze próby, które najlepiej odwzorowały okres walidacji.
- **Szczegóły:** otwiera pełny opis próby, czyli ustawienia algorytmu, ziarno generatora, liczbę ocen, czas obliczeń i powód zatrzymania.

### Wybór prób do porównania

Dwie kolejne zakładki pokazują tylko zaznaczone próby, dlatego najpierw trzeba je wybrać w tabeli.

- Pole wyboru na początku wiersza zaznacza pojedynczą próbę.
- Pole wyboru w nagłówku tabeli zaznacza wszystkie próby na bieżącej stronie.
- **Zaznacz wyniki filtra** zaznacza wszystkie próby, które zostały po filtrowaniu.
- **Najlepsza próba każdej metody** zaznacza dla każdej metody próbę z najmniejszym błędem identyfikacji.

Wybrane próby trafiają do zakładek **Porównanie przebiegów** i **Porównanie parametrów**.

## Porównanie przebiegów

Ta zakładka służy do oceny dopasowania modelu na wykresie. Pokazuje przebiegi glikemii zaznaczonych prób razem z pomiarami CGM, podobnie jak wykresy w pracy, ale pozwala powiększać wykres i porównać kilka prób naraz.

- **Okres pomiarowy:** przełącza między okresem identyfikacji i walidacji.
- **Zakres czasu:** cały okres albo wycinek 48, 24, 12 lub 6 godzin.
- Kółko myszy przybliża i oddala wykres, a przeciągnięcie myszą przesuwa go w czasie.
- Po najechaniu kursorem na wykres pod spodem pojawiają się wartości w danej chwili.
- **Pokaż 24 h inicjalizacji:** dokłada pierwszą dobę okresu, która nie była brana pod uwagę przy liczeniu błędu.
- **Posiłki** i **CGM:** włączają i wyłączają te elementy wykresu.
- Pod wykresem można ukryć pojedyncze modele.

Wartości MSE i RMSE pod wykresem dotyczą zawsze całego ocenianego okresu, niezależnie od powiększenia.

## Porównanie parametrów

Ta zakładka pozwala sprawdzić, czy różne próby znalazły podobne wartości parametrów modelu. Zestawia dziewięć identyfikowanych parametrów zaznaczonych prób.

- **Wartości fizyczne:** parametry w jednostkach użytych w pracy.
- **Skala 0–1:** parametry przeliczone na położenie między dolną (0) a górną (1) granicą identyfikacji. Ułatwia to porównanie parametrów o bardzo różnych rzędach wielkości.

Wykres rozkładu pokazuje, w którym miejscu zakresu znalazły się parametry każdej próby.

## Pobieranie danych

Dane z każdej zakładki można zapisać do pliku CSV, który otwiera się w Excelu lub innym programie do analizy danych. Służy do tego przycisk „Pobierz … (CSV)”. Z tabeli wyników pobierane są próby widoczne po zastosowaniu filtrów, a z pozostałych zakładek przebiegi i parametry zaznaczonych prób.
