# Miasta Polski

Interaktywna mapa miast Polski i statystyki w podziale na województwa.

- [Otwórz mapę](https://bartosztosz.github.io/miasta-polski/)
- [Źródła, licencje i autorzy 16 herbów](https://bartosztosz.github.io/miasta-polski/zrodla.html) ([plik w repozytorium](zrodla.html))
- [Metoda i walidacja](METODA.md)

## Dane i licencje

Licencja [MIT](LICENSE) dotyczy własnego kodu projektu. Nie obejmuje danych mapowych, herbów, zewnętrznych bibliotek, fontów ani kafli.

- [Granice · PRG/GUGiK](https://www.gov.pl/web/gugik/aktualizacja-danych-prg-na-1-stycznia-2026-r): Stan 1.01.2026. Granice miast z A05 po połączeniu wskazanych dzielnic; obrysy województw z A02. Obrysy wybrzeża przycięto na podstawie OSM.
- [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright): ODbL 1.0: linia brzegowa, lasy, jeziora, rzeki oraz większość wartości ludności (tag population). Dane ludności pochodzą z różnych lat; 1.01.2026 to stan wykazu miast, a nie wspólna data pomiaru ludności.
- [GUS · rejestr TERYT](https://eteryt.stat.gov.pl/eTeryt/rejestr_teryt/aktualnosci/aktualnosci.aspx): Wykaz jednostek i kontrola liczby miast (1026). W danych projektu wartość ludności Wrocławia jest osobną korektą opisaną jako GUS; nie traktuj jej jako bieżącego odczytu.
- [Terrain Tiles · Tilezen / AWS](https://registry.opendata.aws/terrain-tiles/): Opcjonalne cieniowanie z kafli Terrarium. Europe terrain data produced using Copernicus data and information funded by the European Union (EU-DEM); SRTM and GMTED2010 data courtesy of the U.S. Geological Survey.
- [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js/tree/v4.7.1): Silnik mapy (BSD 3-Clause), pobierany przez UNPKG. Glify Open Sans są pobierane z serwera CARTO.

**Dane pochodne OpenStreetMap: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).** Zmienioną bazę można pobrać w postaci plików używanych przez mapę: [miasta](miasta_data.js), [punkty miast](miasta_points_data.js), [województwa](woj_data.js), [obrys Polski](pl_data.js), [lasy](lasy_data.js), [jeziora](jeziora_data.js), [rzeki](rzeki_data.js) oraz [dane do statystyk](analityka_data.js). Pliki zawierają dane w strukturze JavaScript. ODbL dotyczy elementów pochodnych OSM, w tym połączonych geometrii zgodnie z jej warunkami; nie zmienia warunków źródłowych materiałów GUGiK, GUS ani grafik. Przetworzenie obejmuje przycięcie do wybrzeża, filtrowanie i przypisanie warstw do województw, łączenie atrybutów ludności i agregację statystyk.

Atrybucję OSM pokazujemy przy mapie, w widoku plakatu i w eksportowanym PNG. Szczegółowe warunki cieniowania: [atrybucja Tilezen](https://github.com/tilezen/joerd/blob/master/docs/attribution.md). Herby zachowują status lub licencje wskazane przy poszczególnych plikach na stronie źródeł.
