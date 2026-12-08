# Lab 2 - GeoPandas i Rasterio

## 1. Cel i zakres

Celem ćwiczenia było przeprowadzenie dwóch analiz przestrzennych:

1. **GeoPandas:** oczyszczenie pomiarów PM2.5, przypisanie czujników do dzielnic Opola oraz analiza pomiarów w pobliżu szkół.
2. **Rasterio:** odczyt pasm Sentinel-2 B04 i B08, obliczenie wskaźnika NDVI, klasyfikacja pokrycia terenu oraz wyznaczenie średniego NDVI w dzielnicach.

Analizy zostały przeprowadzone w notebookach [lab_geopandas.ipynb](<lab_geo/lab_geopandas.ipynb>) i [lab_rasterio.ipynb](<lab_geo/lab_rasterio.ipynb>). Dane wejściowe zostały umieszczone w `lab_geo/dane/`, a wyniki zostały zapisane w katalogach `lab_geo/wyniki/` i `lab_geo/wyniki rasterio/`.

## 2. Przygotowanie

1. Zainstalowane zostało środowisko Python 3.14 wraz z bibliotekami GeoPandas, Rasterio, Shapely, NumPy, Pandas i Matplotlib.
2. Pliki wejściowe zostały umieszczone w katalogu `lab_geo/dane/`: plik CSV z pomiarami PM2.5, pliki GeoJSON z dzielnicami i szkołami oraz rastry B04 i B08.
3. Oba notebooki zostały otwarte w Jupyter Lab, a ich komórki zostały uruchomione kolejno od początku. Poprawność wykonania została potwierdzona brakiem błędów.

Wersje bibliotek zostały sprawdzone w notebooku: GeoPandas 1.2.0, Rasterio 1.5.2 (GDAL 3.12.2) oraz Shapely 2.2.0.

## 3. Część A — analiza wektorowa w GeoPandas

### 3.1. Utworzenie geometrii i wczytanie danych

1. Przykładowy punkt i poligon zostały utworzone za pomocą Shapely. Współrzędne punktu zostały podane w kolejności `(x, y)`, czyli `(długość, szerokość)`.
2. Geometria została połączona z atrybutami w `GeoDataFrame`, któremu przypisano CRS `EPSG:4326`.
3. Plik `pm25_sensors.csv` został wczytany przez Pandas, a pliki GeoJSON — przez `gpd.read_file`.
4. Wymiary tabeli, zakresy wartości, braki danych i duplikaty zostały sprawdzone przed rozpoczęciem analizy.

**Fragment kodu — geometria i układ współrzędnych:**

```python
from shapely.geometry import Point, Polygon
import geopandas as gpd

rynek = Point(17.9226, 50.6681)  # x = longitude, y = latitude
square = Polygon([
    (17.92, 50.66), (17.93, 50.66),
    (17.93, 50.67), (17.92, 50.67),
])
places = gpd.GeoDataFrame(
    {"name": ["Rynek", "Square"]},
    geometry=[rynek, square],
    crs="EPSG:4326",
)
```

Geometrie `Point` i `Polygon`, CRS `EPSG:4326` oraz położenie punktu wewnątrz poligonu zostały potwierdzone w wyniku sprawdzenia.

### 3.2. Kontrola i czyszczenie pomiarów

W surowym pliku zapisanych było 145 wierszy i 5 kolumn. W wyniku kontroli zostały wykryte 3 braki `lat`, 4 braki `lon` (jeden wiersz z pustym `lon` był duplikatem), 5 zduplikowanych wierszy oraz pomiar `pm25 = -999`. Na podstawie wartości `lat` około 17,87 została rozpoznana zamiana współrzędnych, ponieważ Opole leży na szerokości około 50,7°.

| Etap czyszczenia | Liczba wierszy / rezultat |
|---|---:|
| Dane wejściowe | 145 |
| Po usunięciu duplikatów | 140 |
| Po usunięciu brakujących współrzędnych | 134 |
| Naprawione zamienione współrzędne | 3 |
| Po odrzuceniu pomiarów `-999` | **130** |

**Fragment kodu — czyszczenie:**

```python
df = raw.drop_duplicates().dropna(subset=["lat", "lon"]).copy()
swapped = df["lat"].between(14, 24.5) & df["lon"].between(49, 55)
df.loc[swapped, ["lat", "lon"]] = df.loc[swapped, ["lon", "lat"]].to_numpy()
df = df[df["pm25"] >= 0].reset_index(drop=True)
```

### 3.3. Utworzenie warstwy punktowej i układy współrzędnych

Z oczyszczonych współrzędnych została utworzona geometria punktowa; długość geograficzna została przypisana do osi X, a szerokość geograficzna — do osi Y:

```python
sensors = gpd.GeoDataFrame(
    df,
    geometry=gpd.points_from_xy(df["lon"], df["lat"]),
    crs="EPSG:4326",
)
```

Geometria `Point`, CRS `EPSG:4326` oraz zasięg około `[17,79; 50,62; 18,02; 50,77]` zostały sprawdzone. Potwierdzone zostało położenie punktów w Opolu.

![Rozmieszczenie czujników PM2.5 w Opolu](image_142057.png)
*Rozmieszczenie czujników PM2.5 na obszarze Opola.*


Warstwa została przekształcona do `EPSG:2180`, aby odległości i bufory mogły być wyznaczane w metrach. Odległość między dwoma pierwszymi czujnikami została obliczona jako około 0,045° w `EPSG:4326`; wartość ta nie mogła zostać uznana za miarę metryczną. Dla odcinka Gdańsk–Zakopane zostały porównane następujące układy:

| Metoda / CRS | Odległość | Błąd względem geodezyjnej |
|---|---:|---:|
| Geodezyjna (WGS 84) | 569,3 km | — |
| EPSG:2180 | 568,9 km | −0,07% |
| EPSG:3857 | 922,8 km | +62% |

Po reprojekcji do `EPSG:2180` odległość między dwoma pierwszymi czujnikami została obliczona jako około **4906 m**. Zasadność stosowania lokalnego układu metrycznego do pomiarów w Polsce została potwierdzona; `EPSG:3857` nie powinien być wykorzystywany do tego celu.

### 3.4. Poligony i przypisanie pomiarów do dzielnic

Granice 29 dzielnic zostały wczytane z GeoJSON i przekształcone do `EPSG:2180`. Łączna powierzchnia Opola została obliczona jako **148,8 km²**; największa powierzchnia została odnotowana w Czarnowąsach (około 14,1 km²), a najmniejsza — w Borkach (około 0,66 km²).

![Dzielnice Opola według powierzchni](<lab_geo/wyniki/output.png>)

Następnie zostało wykonane złączenie przestrzenne punktów z poligonami za pomocą `gpd.sjoin(..., predicate="within")`. Pomiary zostały pogrupowane według dzielnic, a średnie PM2.5 i liczba czujników zostały obliczone. W rankingu zostały uwzględnione dzielnice z co najmniej trzema czujnikami.

| Wynik | Wartość |
|---|---:|
| Oczyszczone czujniki przypisane do dzielnic | 130 |
| Czujniki bez przypisanej dzielnicy | 0 |
| Dzielnice bez pomiarów | 3 |
| Najwyższa średnia PM2.5 przy minimum 3 czujnikach | Stare Miasto — **29,6 µg/m³** |
| Kolejne najwyższe średnie | Śródmieście — **26,8 µg/m³**; Zaodrze — **22,5 µg/m³** |

Na mapie zostały przedstawione średnie PM2.5 w dzielnicach; w oknie informacyjnym zostały wyświetlone przykładowe atrybuty wybranej dzielnicy.

![Kartogram średniego PM2.5 w dzielnicach Opola z oknem atrybutów](image_140443.png)
*Kartogram średniego stężenia PM2.5 w dzielnicach Opola; okno pokazuje atrybuty wybranej dzielnicy.*

Na mapie zostały pokazane wszystkie dzielnice, natomiast w rankingu powyżej zostały uwzględnione wyłącznie dzielnice z co najmniej trzema czujnikami.

### 3.5. Analiza odległości od szkół

1. Zostało wczytanych 19 szkół, a ich geometrie zostały przekształcone do `EPSG:2180`.
2. Wokół każdej szkoły został utworzony bufor o promieniu 500 m.
3. Czujniki zostały połączone z buforami, a liczba szkół z czujnikiem w pobliżu i średnie PM2.5 zostały obliczone.
4. Bufory zostały połączone i przecięte z granicą miasta; następnie została obliczona część miasta objęta buforami.

| Wskaźnik | Wynik |
|---|---:|
| Szkoły podstawowe | 19 |
| Szkoły z czujnikiem w promieniu 500 m | 11 |
| Średnie PM2.5 w pobliżu szkół | **22,3 µg/m³** |
| Część miasta pokryta buforami | **około 9,5%** |

**Fragment kodu — bufor i złączenie:**

```python
schools = gpd.read_file("dane/opole_schools.geojson").to_crs("EPSG:2180")
buffers = schools.copy()
buffers["geometry"] = schools.buffer(500)

near_schools = gpd.sjoin(
    sensors_m, buffers[["name", "geometry"]], predicate="within"
)
```

Na mapie zostały przedstawione granice dzielnic, bufory 500 m wokół szkół oraz położenie czujników PM2.5.

![Bufory 500 m wokół szkół i lokalizacja czujników PM2.5](image_140750.png)
*Bufory o promieniu 500 m wokół szkół oraz lokalizacja czujników PM2.5.*

### 3.6. Zapis i kontrola wyników

Wyniki zostały zapisane w [wyniki/](<lab_geo/wyniki>): w pliku `pm25.gpkg` umieszczono warstwy `districts` i `sensors`, a plik `pm25_districts.geojson` zapisano w CRS `EPSG:4326`. Plik GeoPackage został ponownie wczytany; potwierdzono, że zawiera 29 dzielnic i CRS `EPSG:2180`.

## 4. Część B — analiza rastrów w Rasterio

### 4.1. Odczyt i porównanie pasm

1. Pliki `S2_L2A_2026-10-06_B04.tiff` (czerwone pasmo Red) i `S2_L2A_2026-10-06_B08.tiff` (bliska podczerwień NIR) zostały otwarte za pomocą Rasterio.
2. Zostały odczytane metadane: CRS, rozmiar, typ danych, rozdzielczość, transformacja i zasięg.
3. Zgodność CRS, wymiarów, rozdzielczości i transformacji obu pasm została sprawdzona i potwierdzona.
4. Pasma i histogram odbicia zostały wyświetlone, a wygenerowane obrazy zapisano w `wyniki rasterio/`.

| Pasmo | CRS | Wymiary (wiersze × kolumny) | Typ danych | Rozdzielczość |
|---|---|---:|---|---|
| Red (B04) | EPSG:4326 | 1717 × 2083 | float32 | ok. 0,00009° |
| NIR (B08) | EPSG:4326 | 1717 × 2083 | float32 | ok. 0,00009° |

![Wizualizacja pasm czerwonego B04 i NIR B08](<lab_geo/wyniki rasterio/bands_red_nir.png>)
*Wizualizacja odbicia w paśmie czerwonym B04 i bliskiej podczerwieni B08.*

![Histogram wartości odbicia pasm B04 i B08](<lab_geo/wyniki rasterio/bands_histogram.png>)
*Histogram wartości odbicia w pasmach B04 i B08.*

### 4.2. Reprojekcja i obliczenie NDVI

1. Oba pasma zostały przekształcone do wspólnego układu metrycznego `EPSG:2180` i rozdzielczości 10 m za pomocą `rasterio.warp.reproject`.
2. Nieprawidłowe komórki zostały oznaczone jako `NaN`.
3. Dla każdej prawidłowej komórki został obliczony wskaźnik:

```text
NDVI = (NIR - RED) / (NIR + RED)
```

4. Podsumowanie wartości zostało zapisane, a mapa i histogram NDVI zostały wygenerowane.

**Fragment kodu — obliczenie wskaźnika:**

```python
valid_ndvi = (
    np.isfinite(red_projected)
    & np.isfinite(nir_projected)
    & ((nir_projected + red_projected) != 0)
)
ndvi = np.full(target_shape, np.nan, dtype="float32")
np.divide(
    nir_projected - red_projected,
    nir_projected + red_projected,
    out=ndvi,
    where=valid_ndvi,
)
```

| Parametr rastra NDVI | Wynik |
|---|---:|
| CRS | EPSG:2180 |
| Rozdzielczość piksela | 10 m |
| Wymiary (wiersze × kolumny) | 1736 × 1348 |
| Liczba prawidłowych pikseli | 2 115 847 |
| Minimum / maksimum | −0,636 / 0,931 |
| Średnia | **0,553** |

![Mapa wskaźnika NDVI](<lab_geo/wyniki rasterio/ndvi_map.png>)
*Przestrzenny rozkład wskaźnika NDVI.*

![Histogram wartości NDVI](<lab_geo/wyniki rasterio/ndvi_histogram.png>)
*Histogram wartości NDVI z zaznaczoną granicą wartości zero.*

### 4.3. Klasy pokrycia terenu

Prawidłowe piksele zostały sklasyfikowane według progów NDVI. Powierzchnia została obliczona na podstawie rozdzielczości 10 m, a wyniki zostały zapisane w `ndvi_class_summary.csv` i `ndvi_classes_2180.tif`.

| Klasa NDVI | Próg | Powierzchnia [ha] | Udział |
|---|---|---:|---:|
| Woda | NDVI < 0 | 178,8 | 0,8% |
| Zabudowa / goła gleba | 0 ≤ NDVI < 0,2 | 2 478,6 | 11,7% |
| Rzadka roślinność | 0,2 ≤ NDVI < 0,5 | 5 447,2 | 25,7% |
| Gęsta roślinność | NDVI ≥ 0,5 | 13 053,8 | 61,7% |

![Klasy pokrycia terenu wyznaczone z NDVI](<lab_geo/wyniki rasterio/ndvi_classes.png>)
*Klasy pokrycia terenu wyznaczone na podstawie progów NDVI.*

### 4.4. Średnie NDVI w dzielnicach

Granice dzielnic zostały przekształcone do `EPSG:2180`. Dla każdego poligonu zostały wyznaczone piksele rastra leżące w jego granicach, a statystyki NDVI zostały obliczone. Średnie wartości zostały przedstawione na mapie, a wyniki zostały zapisane w `district_ndvi_stats.csv`.

| Dzielnica | Średnie NDVI |
|---|---:|
| Grudzice | 0,717 |
| Nadodrze | 0,661 |
| Malina | 0,539 |
| Grotowice | 0,509 |
| Kolonia Gosławicka | 0,492 |

![NDVI i średnie NDVI w dzielnicach](<lab_geo/wyniki rasterio/ndvi_districts.png>)
*Mapa NDVI oraz średnich wartości wskaźnika w dzielnicach.*

### 4.5. Zapis i kontrola GeoTIFF

Końcowy raster NDVI został zapisany jako `ndvi_rasterio_2180.tif` z CRS `EPSG:2180`, rozdzielczością 10 m i wartością NoData równą `NaN`. Plik został ponownie otwarty, a CRS i wymiary zostały sprawdzone za pomocą asercji. Plik wynikowy i raster klas zostały umieszczone w [wyniki rasterio/](<lab_geo/wyniki rasterio>).

## 5. Wnioski

- Przed analizą przestrzenną powinna zostać sprawdzona jakość tabeli, poprawność współrzędnych i układ CRS.
- Za pomocą złączeń przestrzennych pomiary PM2.5 zostały przypisane do dzielnic, a otoczenie szkół zostało przeanalizowane.
- Do pomiarów powierzchni i odległości został zastosowany metryczny układ `EPSG:2180`, a oba pasma Sentinel-2 zostały przekształcone do zgodnej siatki.
- Średnia NDVI dla całego obszaru została obliczona jako 0,553; największy udział został odnotowany dla klasy gęstej roślinności (61,7%).
- Wnioski o jakości powietrza zostały oparte na dostępnych pomiarach czujników, a wyniki NDVI — na obrazie satelitarnym z analizowanego terminu.
