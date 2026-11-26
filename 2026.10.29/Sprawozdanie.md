# Lab 1 - Mapy wysokorozdzielcze - CIR

## Cel ćwiczenia

Celem ćwiczenia było pobranie z serwisu Geoportal wysokorozdzielczej ortofotomapy w wariancie CIR (Color Infrared), a następnie wykorzystanie jej do obliczenia wskaźnika NDVI w programie QGIS. W drugiej części zadania wynik rastrowy połączono z obszarami wektorowymi i obliczono statystyki NDVI dla poszczególnych obszarów za pomocą narzędzia **Statystyki strefowe**.

Obrazowanie CIR wykorzystuje kanał bliskiej podczerwieni. Dzięki temu roślinność, która silnie odbija promieniowanie NIR, jest łatwiejsza do odróżnienia od pozostałych obiektów niż na obrazie w barwach naturalnych. Wskaźnik NDVI pozwala dodatkowo ocenić względną kondycję i gęstość roślinności na podstawie różnicy odbicia w zakresie NIR i czerwieni.

## Pobieranie danych z geoportal

W serwisie Geoportal otwarto sekcję **Pobierz dane**. Następnie w panelu warstw wybrano **Dane do pobrania > Ortofotomapa > Ortofotomapa wg rozdzielczości**.

![Geoportal - wybranie warstwy](image_154832.png)
*Geoportal - wybranie warstwy*

Na mapie wskazano obszar Opola obejmujący ratusz. Dla tego obszaru wybrano arkusz **M-33-48-D-d-3-4 2025 CIR**, wykonany 13 czerwca 2025 roku, i pobrano odpowiadające mu dane rastrowe.

![Geoportal - pobranie danych](image_154845.png)
*Geoportal - pobranie danych*

## Obliczanie NDVI

Pobrany plik zaimportowano do projektu QGIS jako warstwę rastrową. Ortofotomapa CIR składa się z kanałów: NIR, czerwony (R) i zielony (G).

![QGIS - zaimportowanie danych](image_155446.png)
*QGIS - zaimportowanie danych*

Do utworzenia nowej warstwy rastrowej użyto narzędzia **Raster > Kalkulator rastra**. Zastosowano wzór:

```text
NDVI = (NIR - RED) / (NIR + RED)
```

W odniesieniu do pobranych danych oznacza to:

```text
NDVI = (kanał 1 - kanał 2) / (kanał 1 + kanał 2)
```

W kalkulatorze rastra wskazano warstwę wejściową oraz zapisano wynik jako nową warstwę NDVI. Zastosowanie wzoru piksel po pikselu utworzyło rastrową mapę z wartościami wskaźnika dla całego analizowanego obszaru.

![QGIS - obliczanie NDVI](image_155813.png)
*QGIS - obliczanie NDVI*

![QGIS - utworzona warstwa NDVI](image_175725.png)
*QGIS - utworzona warstwa NDVI*

Na poniższej wizualizacji przedstawiono render wynikowej warstwy w skali szarości. Taki sposób prezentacji nie służy do oglądania obrazu, lecz do dalszej analizy wartości NDVI. Każdy odcień szarości odpowiada wartości wskaźnika zapisanej w rastrze.

![Render utworzonej warstwy NDVI w QGIS](NDVI.png)
*Render utworzonej warstwy NDVI w QGIS*

![Ortofotomapa typu CIR pobrana z geoportal](83854_1558844_M-33-48-D-d-3-4_skompresowany.jpg)
*Ortofotomapa typu CIR pobrana z geoportal*

Zestawienie ortofotomapy CIR i warstwy NDVI pokazuje różnicę między obrazem źródłowym a produktem analitycznym. Ortofotomapa przedstawia dane w barwach umownych, natomiast NDVI przedstawia obliczoną wartość wskaźnika dla każdego piksela.

## Obliczanie statystyk

W celu podsumowania wyników utworzono tymczasową warstwę wektorową z obszarem analizy.

![QGIS - utworzenie tymczasowej warstwy z obszarem](image_175808.png)
*QGIS - utworzenie tymczasowej warstwy z obszarem*

Następnie przygotowano warstwę obiektów powierzchniowych. Korzystając z wtyczki **GIS Support**, na podstawie obszaru wskazanego w warstwie **obszar** pobrano dane o działkach i dodano je do projektu jako osobną warstwę tymczasową. Każdy obiekt tej warstwy stanowił oddzielną strefę, dla której można było wyznaczyć statystyki wartości NDVI.

![QGIS - pobranie danych o działkach do osobnej warstwy tymczasowej](image_180456.png)
*QGIS - pobranie danych o działkach do osobnej warstwy tymczasowej*

W narzędziu **Algorytmy przetwarzania > Statystyki strefowe** jako raster wejściowy wskazano warstwę NDVI, a jako warstwę stref — przygotowaną warstwę działek. Narzędzie obliczyło statystyki wartości pikseli znajdujących się w granicach każdego obszaru i zapisało wyniki w atrybutach warstwy wektorowej.

![QGIS - obliczanie statystyk (1/2)](image_183422.png)
*QGIS - obliczanie statystyk - ustawienia*

![QGIS - obliczanie statystyk (2/2)](image_183435.png)
*QGIS - obliczanie statystyk - ukończone*

Po wykonaniu operacji sprawdzono ustawienia i pola utworzonej warstwy wynikowej. Skonfigurowano ją do wyświetlania za pomocą symbolu stopniowego. Zastosowano paletę kolorów **RdYlGn** i podział na **10 klas**.

![QGIS - ustawienia utworzonej warstwy ze statystykami (1/2)](image_183520.png)
*QGIS - ustawienia wyświetlania i palety kolorów*

Histogram przedstawia rozkład wartości w warstwie, a przypisane do klas kolory pokazują, jak poszczególne zakresy wartości są odwzorowane na mapie.

![QGIS - ustawienia utworzonej warstwy ze statystykami (2/2)](image_183526.png)
*QGIS - histogram wartości*

![QGIS - warstwa z obliczonymi statystykami](image_183544.png)
*QGIS - warstwa z obliczonymi statystykami*

W tabeli atrybutów warstwy wynikowej znajdują się pola ze statystykami obliczonymi dla poszczególnych działek. Pozwalają one porównać obszary pod względem wartości NDVI, a tym samym ocenić, gdzie udział lub kondycja roślinności jest większa.