# Madagascar — OpenStreetMap places and cities

The named places and the cities of **Madagascar** (MG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 51,146 places in 5 part(s) of this repository
- 21,802 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 5,178 transport stops and 223 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **8 cities**, **119 towns** and 21,675 smaller settlements, 21,802 rows in all:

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
| Ambohimahasoa | town | -21.1064 | 47.2144 |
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
| Bezaha | town | -23.5024 | 44.5012 |
| Brickaville | town | -18.8209 | 49.0694 |
| Dzamandzar | town | -13.3516 | 48.1944 |
| Ejeda | town | -24.3484 | 44.5152 |
| Fandriana | town | -20.2388 | 47.3784 |
| Farafangana | town | -22.8218 | 47.8307 |
| Faratsiho | town | -19.4051 | 46.9508 |
| Fenoarivo Atsinanana | town | -17.3820 | 49.4100 |
| Fenoarivobe | town | -18.4518 | 46.5643 |
| Hell-Ville | town | -13.4054 | 48.2743 |
| Iakora | town | -23.1008 | 46.6593 |
| Ifanadiana | town | -21.3030 | 47.6367 |
| Ihosy | town | -22.4032 | 46.1290 |
| Ikalamavony | town | -21.1671 | 46.5980 |
| Ikongo | town | -21.8785 | 47.4359 |
| Imerintsiatosika | town | -18.9812 | 47.3239 |
| Isoanala | town | -23.8353 | 45.7145 |
| Ivohibe | town | -22.4810 | 46.8881 |
| Kandreho | town | -17.4841 | 46.0947 |
| Maevatanàna | town | -16.9497 | 46.8283 |
| Mahabo | town | -20.3801 | 44.6677 |
| Mahanoro | town | -19.9002 | 48.8095 |
| Mahavelona | town | -17.6789 | 49.5119 |
| Mahitsy | town | -18.7482 | 47.3453 |
| Maintirano | town | -18.0609 | 44.0239 |
| Malaimbandy | town | -20.3447 | 45.5955 |
| Mampikony | town | -16.0931 | 47.6427 |
| Manakara | town | -22.1450 | 48.0114 |
| Mananara Avaratra | town | -16.1688 | 49.7656 |
| Mananjary | town | -21.2385 | 48.3463 |
| Mandoto | town | -19.5790 | 46.2882 |
| Mandritsara | town | -15.8443 | 48.8239 |
| Manja | town | -21.4341 | 44.3304 |
| Manjakandriana | town | -18.9211 | 47.8113 |
| Maroantsetra | town | -15.4349 | 49.7423 |
| Marolambo | town | -20.0490 | 48.1304 |
| Marovoay | town | -16.1088 | 46.6420 |
| Miandrivazo | town | -19.5312 | 45.4588 |
| Miarinarivo | town | -18.9560 | 46.9067 |
| Midongy Atsimo | town | -23.5896 | 47.0169 |
| Mitsinjo | town | -16.0115 | 45.8661 |
| Morafenobe | town | -17.8190 | 44.9251 |
| Moramanga | town | -18.9472 | 48.2304 |
| Morombe | town | -21.7440 | 43.3593 |
| Morondava | town | -20.2951 | 44.2786 |
| Namakia | town | -15.9127 | 45.8381 |
| Nosy Varika | town | -20.5829 | 48.5323 |
| Port-Bergé | town | -15.5669 | 47.6207 |
| Ranohira | town | -22.5568 | 45.4141 |
| Ranomafana | town | -21.2595 | 47.4547 |
| Sakaraha | town | -22.9119 | 44.5324 |
| Sambava | town | -14.2550 | 50.1557 |
| Sandrakatsy | town | -16.3389 | 49.6109 |
| Soalala | town | -16.1029 | 45.3285 |
| Soanierana Ivongo | town | -16.9203 | 49.5854 |
| Soavinandriana | town | -19.1708 | 46.7387 |
| Tanambe | town | -17.3874 | 48.4479 |
| Tsaratanàna | town | -16.7960 | 47.6510 |
| Tsihombe | town | -25.3185 | 45.4841 |
| Tsiroanomandidy | town | -18.7698 | 46.0495 |
| Tsivory | town | -24.0708 | 46.0761 |
| Vangaindrano | town | -23.3499 | 47.6048 |
| Vatomandry | town | -19.3336 | 48.9790 |
| Vavatenina | town | -17.4675 | 49.1962 |
| Vohemar | town | -13.3553 | 50.0071 |
| Vohipeno | town | -22.3549 | 47.8400 |
| Vondrozo | town | -22.8204 | 47.3211 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
