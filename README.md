# Zambia — OpenStreetMap places and cities

The named places and the cities of **Zambia** (ZM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 43,600 places in 4 part(s) of this repository
- 1,604 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 823 transport stops and 122 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **8 cities**, **119 towns** and 1,477 smaller settlements, 1,604 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Chipata | city | -13.6391 | 32.6458 |
| Kabwe | city | -14.4434 | 28.4465 |
| Kasama | city | -10.2045 | 31.1877 |
| Kitwe | city | -12.8204 | 28.2156 |
| Livingstone | city | -17.8531 | 25.8614 |
| Luanshya | city | -13.1319 | 28.4175 |
| Lusaka | city | -15.4163 | 28.2818 |
| Ndola | city | -12.9693 | 28.6366 |
| Batoka | town | -16.7739 | 27.2477 |
| Chadiza | town | -14.0615 | 32.4345 |
| Chalimbana | town | -15.3815 | 28.7003 |
| Chama | town | -11.2164 | 33.1586 |
| Chambishi | town | -12.6346 | 28.0665 |
| Chavuma | town | -13.0815 | 22.6901 |
| Chiengi | town | -8.6606 | 29.1599 |
| Chilanga | town | -15.5587 | 28.2755 |
| Chililabombwe | town | -12.3681 | 27.8357 |
| Chingola | town | -12.5475 | 27.8600 |
| Chinsali | town | -10.5500 | 32.0661 |
| Chipangali | town | -13.2164 | 32.7637 |
| Chipembe | town | -14.5302 | 31.0139 |
| Chirundu | town | -16.0320 | 28.8515 |
| Chisamba | town | -14.9799 | 28.3761 |
| Chisekesi | town | -16.4394 | 27.4777 |
| Chitokoloki | town | -13.8326 | 23.2124 |
| Choma | town | -16.8142 | 26.9779 |
| Chongwe | town | -15.3275 | 28.6813 |
| Fisenge | town | -13.0712 | 28.4630 |
| Garneton | town | -12.7414 | 28.1790 |
| Gwembe | town | -16.4975 | 27.6050 |
| Isoka | town | -10.1535 | 32.6369 |
| Itezhi-Tezhi | town | -15.7439 | 26.0182 |
| Kabompo | town | -13.5985 | 24.2080 |
| Kacholola | town | -14.7637 | 30.5957 |
| Kafue | town | -15.7445 | 28.1755 |
| Kakumbi | town | -13.1142 | 31.8054 |
| Kalabo | town | -14.9950 | 22.6745 |
| Kalene Hill | town | -11.1684 | 24.1865 |
| Kaleya | town | -15.8922 | 27.6804 |
| Kalomo | town | -17.0237 | 26.4899 |
| Kalulu | town | -9.6008 | 31.9947 |
| Kalulushi | town | -12.8411 | 28.0948 |
| Kalumbila | town | -12.2221 | 25.4114 |
| Kanyembo | town | -9.6325 | 28.7452 |
| Kaoma | town | -14.7963 | 24.7970 |
| Kapiri Mposhi | town | -13.9699 | 28.6786 |
| Kaputa | town | -8.4733 | 29.6638 |
| Kasaka | town | -13.4885 | 23.4517 |
| Kasakalabwe | town | -8.7897 | 31.0820 |
| Kasempa | town | -13.4583 | 25.8315 |
| Kasenengwa | town | -13.5688 | 32.4783 |
| Kasesha | town | -8.6887 | 31.4914 |
| Kashikishi | town | -9.3199 | 28.7386 |
| Katete | town | -14.0602 | 32.0427 |
| Kawambwa | town | -9.7920 | 29.0770 |
| Kazembe | town | -9.8236 | 28.7594 |
| Kazungula | town | -17.7878 | 25.2760 |
| Kubemba | town | -13.4468 | 23.6651 |
| Lavushimanda | town | -12.6745 | 31.0094 |
| Limulunga | town | -15.1292 | 23.1475 |
| Luangwa | town | -15.6226 | 30.4010 |
| Lubwe | town | -11.1085 | 29.6407 |
| Lufwanyama | town | -12.8568 | 27.6253 |
| Lukulu | town | -14.3768 | 23.2390 |
| Lumezi | town | -12.5416 | 33.0396 |
| Lumwana | town | -11.8250 | 25.1376 |
| Lundazi | town | -12.2927 | 33.1742 |
| Lunte | town | -10.2119 | 30.2335 |
| Luwingu | town | -10.2648 | 29.9241 |
| Maamba | town | -17.3553 | 27.2242 |
| Magoye | town | -16.0004 | 27.6079 |
| Malundu | town | -10.5263 | 28.6552 |
| Mambwe | town | -13.2939 | 32.0887 |
| Mansa | town | -11.2007 | 28.8894 |
| Manyinga | town | -13.4192 | 24.3304 |
| Masansa | town | -13.9408 | 29.3871 |
| Matabula | town | -14.1000 | 27.4217 |
| Mazabuka | town | -15.8585 | 27.7613 |
| Mbala | town | -8.8456 | 31.3709 |
| Mbereshi | town | -9.7376 | 28.7886 |
| Minga | town | -14.3681 | 31.1818 |
| Mkushi | town | -13.6189 | 29.3912 |
| Mongu | town | -15.2669 | 23.1365 |
| Monze | town | -16.2760 | 27.4764 |
| Mpika | town | -11.8432 | 31.4555 |
| Mpongwe | town | -13.5116 | 28.1561 |
| Mporokoso | town | -9.3706 | 30.1219 |
| Mpulo | town | -13.8786 | 28.9068 |
| Mpulungu | town | -8.7662 | 31.1196 |
| Mufulira | town | -12.5512 | 28.2409 |
| Mulobezi | town | -16.7771 | 25.1709 |
| Mumbeji | town | -13.8620 | 23.6704 |
| Mumbwa | town | -14.9850 | 27.0614 |
| Mungwi | town | -10.1722 | 31.3667 |
| Munkanta | town | -9.8023 | 29.0521 |
| Munkumpu | town | -13.5863 | 27.8233 |
| Mununga | town | -9.0430 | 29.0467 |
| Muoyo | town | -15.5710 | 23.2573 |
| Muyombe | town | -10.5725 | 33.4536 |
| Muzoka | town | -16.6765 | 27.3154 |
| Mwandi | town | -17.5144 | 24.8239 |
| Mwansabombwe | town | -9.9288 | 28.7685 |
| Mwense | town | -10.3842 | 28.6980 |
| Mwinilunga | town | -11.7315 | 24.4260 |
| Nakonde | town | -9.3315 | 32.7548 |
| Namwala | town | -15.7512 | 26.4371 |
| Natukoma | town | -16.3660 | 22.5800 |
| Nchelenge | town | -9.3476 | 28.7353 |
| Nyimba | town | -14.5565 | 30.8294 |
| Pemba | town | -16.5207 | 27.3631 |
| Petauke | town | -14.2502 | 31.3298 |
| Rufunsa | town | -15.0813 | 29.6344 |
| Samfya | town | -11.3685 | 29.5517 |
| Senanga | town | -16.1041 | 23.3018 |
| Serenje | town | -13.2322 | 30.2371 |
| Sesheke | town | -17.4809 | 24.2945 |
| Shangombo | town | -16.3215 | 22.1005 |
| Siavonga | town | -16.5365 | 28.7102 |
| Sinazongwe | town | -17.2610 | 27.4606 |
| Sinda | town | -14.2133 | 31.7590 |
| Sioma | town | -16.6019 | 23.5028 |
| Solwezi | town | -12.1821 | 26.3991 |
| Thendere | town | -10.2593 | 33.3710 |
| Vubwi | town | -14.0424 | 32.8655 |
| Waitwika | town | -9.4503 | 32.5879 |
| Zambezi | town | -13.5501 | 23.1152 |
| Zimba | town | -17.3171 | 26.1960 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
