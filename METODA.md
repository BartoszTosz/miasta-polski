# Miasta Polski - metoda i walidacja liczby miast

## Źródło
PRG `00_jednostki_administracyjne.zip` → `A05_Granice_jednostek_ewidencyjnych.shp`
(rocznik **1.01.2026**). CRS = **EPSG:4258** (ETRS89 geo, stopnie) → Mapbox-ready, bez reprojekcji.

## Reguła budowy (co jest miastem)
Miasto = każdy wiersz z sufiksem kodu TERYT:
- `_1` gmina miejska (samodzielne miasto) - 299
- `_4` miasto w gminie miejsko-wiejskiej - 724

PLUS 3 wielkie miasta, które w A05 istnieją **tylko** jako dzielnice/delegatury (brak wiersza `_1`),
więc trzeba je **scalić (dissolve) w jeden poligon**:
- Warszawa = 18 dzielnic `_8` (T6 `1465**`)
- Łódź = 5 delegatur `_9` (T6 `1061**`)
- Kraków = 4 delegatury `_9` (T6 `1261**`)

Ignorujemy: `_2` gmina wiejska, `_3`/`_5` obszar wiejski. (Wrocław/Poznań/Szczecin są pojedynczym `_1` - nie scalamy.)

Suma: 299 + 724 + 3 = **1026**.

## Kolor: miasto na prawach powiatu vs reszta
`na prawach powiatu` = wiersz `_1` z kodem powiatu `>= 61`, plus 3 scalone wielkie miasta.
UWAGA: stary mazowiecki skrypt używał `61-65` - działa tylko dla Mazowsza (5 szt.). W skali kraju
kody idą wyżej (Śląsk = 19 npp, kody 61-79). Poprawny warunek to `>= 61`. Razem = **66**.

## Jak sprawdzamy poprawność liczby (3 niezależne kotwice)
1. **Suma krajowa** = 1026 (oficjalny GUS, stan 1.01.2026). Wyjście = 1026. ✓
2. **Miasta na prawach powiatu** = 66 (liczba stała, znana). Wyjście = 66. ✓
3. **Per województwo** vs tabela Wikipedii (stan 2025, RAZEM 1020) + 6 nowych miast z 1.01.2026
   (Branice→opolskie, Janów→śląskie, Janów Podlaski→lubelskie, Małkinia Górna+Stanisławów+Staroźreby→mazowieckie).
   Każdy sprawdzalny wiersz zgadza się co do jednego (np. mazowieckie 111+3=114, opolskie 37+1=38).

Dodatkowo kontrola mechaniczna: każde miasto na prawach powiatu = dokładnie 1 obiekt
(łapie błąd niescalonych dzielnic). Granice: test containment (poligon leży w swoim województwie) - niski priorytet.

## Wyjście
`data_out/miasta_polska.geojson` (+ `.gpkg`), 1026 obiektów.
Atrybuty: `TERYT, NAZWA, WOJ, POWIAT_KOD, NPP (bool), KATEGORIA`.

## Obrys województw + wybrzeże (mapa)
Obrys = **dissolve powiatów A02**, a następnie **przycięcie do fizycznej linii brzegowej**.
Powód: granice administracyjne PRG (A01 i A02) obejmują morskie wody wewnętrzne (Zatoka
Pucka, Zalew Wiślany/Szczeciński, baseny portów) - bez przycięcia góra wychodzi prostą kreską,
a nadmorskie miasta "wchodzą w morze". Natural Earth 10m jest za grube (ucina mierzeję helską),
więc linia brzegowa = **OSM land-polygons-complete-4326** (`Downloads\land-polygons-complete-4326.zip`).
Metoda (szybka): czytamy OSM tylko dla pasa wybrzeża (bbox `13.5,53.2,23.7,55.3`), liczymy
morze = prostokąt - ląd, i **odejmujemy morze** (`difference`) od obrysów i poligonów miast,
tylko dla obiektów trafionych indeksem przestrzennym (reszta kraju nietknięta, ~34 s).
Przycina to KAŻDE nadmorskie miasto do brzegu i zachowuje cienki ląd (Hel, Mierzeja Wiślana).
Skrypt: `scripts/build_coast_osm.py`. Wyjście: `map/woj_data.js` + `map/miasta_data.js`.

## Render (mapa web)
`map/index.html` - MapLibre GL JS (bez tokena/konta), dane inline (otwiera się dwuklikiem),
kolor binarny po `NPP` (`#ed1c24` / `#f5989b`), obrys czarny, etykiety, dropdown + `?woj=` param.
Gotchy: źródło miast MUSI mieć `tolerance: 0` (inaczej geojson-vt wycina małe poligony przy
oddaleniu); glify Open Sans z `basemaps.cartocdn.com`. Opcjonalne cieniowanie terenu korzysta z kafli Tilezen / AWS w formacie Terrarium. Źródła i licencje: [README](README.md) i [atrybucja](zrodla.html).

## Skrypty
- `scripts/inspect_national_a05.py` - rozpoznanie struktury A05 (sufiksy, pocięte miasta)
- `scripts/inspect_split_cities.py` - potwierdzenie, że tylko Warszawa/Łódź/Kraków bez `_1`
- `scripts/count_validate.py` - licznik per województwo (atrybuty) → `data_out/city_counts_per_woj.csv`
- `scripts/build_cities_pl.py` - buduje warstwę poligonów (dissolve + klasyfikacja)
