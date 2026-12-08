# Madagascar — OpenStreetMap places and cities

The named places and the cities of **Madagascar** (MG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 51,042 places in 5 part(s) of this repository
- 21,763 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **8 cities**, **119 towns** and 21,636 smaller settlements, 21,763 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Antananarivo | city | -18.9100 | 47.5256 |
| Antsirabe | city | -19.8714 | 47.0347 |
| Antsiranana | city | -12.2780 | 49.2914 |
| Fianarantsoa | city | -21.4564 | 47.0851 |
| Mahajanga | city | -15.7181 | 46.3173 |
| Toamasina | city | -18.1554 | 49.4098 |
| Tolagnaro | city | -25.0290 | 46.9967 |
| Toliara | city | -23.3542 | 43.6697 |
| Ambalavao | town | -21.8316 | 46.9385 |
| Ambanja | town | -13.6814 | 48.4528 |
| Ambato Boeny | town | -16.4717 | 46.7148 |
| Ambatofinandrahana | town | -20.5506 | 46.8032 |
| Ambatolahy | town | -20.0125 | 45.5386 |
| Ambatolampy | town | -19.3858 | 47.4272 |
| Ambatomainty | town | -17.6964 | 45.6655 |
| Ambatondrazaka | town | -17.8237 | 48.4267 |
| Ambatry | town | -23.8525 | 44.4091 |
| Ambilobe | town | -13.1944 | 49.0500 |
| Amboasary | town | -25.0359 | 46.3853 |
| Ambodifotatra | town | -16.9996 | 49.8526 |
| Ambohidratrimo | town | -18.8186 | 47.4395 |
| Ambohimahasoa | town | -21.1064 | 47.2145 |
| Ambondromamy | town | -16.4369 | 47.1569 |
| Ambositra | town | -20.5328 | 47.2450 |
| Ambovombe | town | -25.1784 | 46.0877 |
| Ambovombe | town | -20.7781 | 47.0761 |
| Ampanihy | town | -24.6927 | 44.7464 |
| Amparafaravola | town | -17.5873 | 48.2237 |
| Analalava | town | -14.6320 | 47.7487 |
| Analavory | town | -18.9746 | 46.7162 |
| Andapa | town | -14.6623 | 49.6518 |
| Andilamena | town | -17.0141 | 48.5725 |
| Andohanilakaka | town | -22.7004 | 45.2147 |
| Andriamena | town | -17.4477 | 47.5046 |
| Anjozorobe | town | -18.4012 | 47.8820 |
| Ankadinondry Sakay | town | -19.0002 | 46.4633 |
| Ankazoabo | town | -22.2927 | 44.5101 |
| Ankazobe | town | -18.3144 | 47.1145 |
| Ankazomiriotra | town | -19.6599 | 46.5333 |
| Ankililoaka | town | -22.7728 | 43.6145 |
| Ankilizato | town | -20.4101 | 45.0487 |
| Ankilizato | town | -20.4088 | 45.0464 |
| Anosibe an'ala | town | -19.4382 | 48.2060 |
| Antalaha | town | -14.9012 | 50.2810 |
| Antanambao Manampontsy | town | -19.4853 | 48.5738 |
| Antanifotsy | town | -19.6612 | 47.3236 |
| Antanimora | town | -24.8190 | 45.6576 |
| Antsalova | town | -18.6758 | 44.6219 |
| Antsohihy | town | -14.8775 | 47.9871 |
| Arivonimamo | town | -19.0088 | 47.1798 |
| Bealanana | town | -14.5424 | 48.7482 |
| Befandriana | town | -15.2547 | 48.5420 |
| Bekily | town | -24.2220 | 45.3189 |
| Belo-Tsiribihina | town | -19.7014 | 44.5484 |
| Beloha | town | -25.1737 | 45.0610 |
| Beroroha | town | -21.6798 | 45.1698 |
| Besalampy | town | -16.7484 | 44.4909 |
| Betafo | town | -19.8386 | 46.8562 |
| Betioky | town | -23.7186 | 44.3795 |
| Betroka | town | -23.2672 | 46.0971 |

The other 67 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
