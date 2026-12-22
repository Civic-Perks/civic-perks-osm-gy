# Guyana — OpenStreetMap places and cities

The named places and the cities of **Guyana** (GY), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 8,223 places in 1 part(s) of this repository
- 1,273 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 126 transport stops and 8 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **10 cities**, **103 towns** and 1,160 smaller settlements, 1,273 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Anna Regina | city | 7.2622 | -58.4822 |
| Bartica | city | 6.4053 | -58.6214 |
| Fort Wellington | city | 6.3922 | -57.5958 |
| Georgetown | city | 6.8033 | -58.1455 |
| Lethem | city | 3.3750 | -59.7959 |
| Linden | city | 6.0100 | -58.3125 |
| Mabaruma | city | 8.2016 | -59.7867 |
| New Amsterdam | city | 6.2426 | -57.5168 |
| Paradise | city | 6.7701 | -57.9980 |
| Vreed-En-Hoop | city | 6.8092 | -58.1848 |
| Agatash | town | 6.3772 | -58.6170 |
| Aishalton / Aishara toon | town | 2.4777 | -59.3211 |
| Alness | town | 6.2215 | -57.2933 |
| Annai | town | 3.9518 | -59.1287 |
| Arau | town | 6.3885 | -61.1595 |
| Awarewaunau | town | 2.6506 | -59.1978 |
| Belladrum | town | 6.5049 | -57.7000 |
| Belle West | town | 6.7181 | -58.2550 |
| Better Hope | town | 6.8169 | -58.0894 |
| Bloomfield | town | 6.2328 | -57.3236 |
| Bonfim | town | 3.3614 | -59.8427 |
| Bush Lot | town | 6.4086 | -57.6141 |
| Buxton | town | 6.7950 | -58.0257 |
| Canal No. 2 | town | 6.7338 | -58.2821 |
| Cane Field | town | 6.2482 | -57.4901 |
| Cane Grove | town | 6.6253 | -57.9219 |
| Charity | town | 7.3960 | -58.5974 |
| Chenapau | town | 4.9849 | -59.5777 |
| Corriverton | town | 5.8947 | -57.1383 |
| Crabwood Creek | town | 5.8411 | -57.1546 |
| Craig | town | 6.6875 | -58.1815 |
| Cumberland | town | 6.2538 | -57.4942 |
| Dartmouth | town | 7.3636 | -58.5005 |
| Den Amstel | town | 6.8532 | -58.2538 |
| Dundee | town | 6.5550 | -57.7691 |
| Enmore | town | 6.7559 | -57.9915 |
| Farm | town | 6.8699 | -58.3886 |
| Goed Fortuin | town | 6.7849 | -58.1927 |
| Golden Grove | town | 6.7060 | -58.1882 |
| Good Intent | town | 6.7142 | -58.2080 |
| Herstelling | town | 6.7461 | -58.1862 |
| Huist T'Dieren | town | 7.0493 | -58.4843 |
| Imbaimadai | town | 5.7035 | -60.2955 |
| Ithaca | town | 6.2276 | -57.5425 |
| Ituni | town | 5.5325 | -58.2572 |
| Jawalla | town | 5.6692 | -60.4814 |
| Kaibarupai | town | 5.0395 | -59.9725 |
| Kaieteur | town | 5.1666 | -59.4923 |
| Kamarang | town | 5.8651 | -60.6128 |
| Karasabai | town | 4.0336 | -59.5431 |
| Kastev | town | 6.8804 | -58.3151 |
| Kasuela | town | 3.2782 | -57.5999 |
| Kildonan Ketting | town | 6.2028 | -57.2687 |
| Kopanang | town | 4.9591 | -59.8587 |
| Kumaka | town | 7.6436 | -58.9530 |
| Kurukubaru | town | 4.7440 | -59.8957 |
| Kurupukari | town | 4.6648 | -58.6684 |
| Kwakwani | town | 5.2669 | -58.0607 |
| Lancaster | town | 5.8256 | -58.2494 |
| Leguan | town | 6.9142 | -58.4047 |
| Lichfield | town | 6.4655 | -57.6615 |
| Little Biabu | town | 6.5401 | -57.8768 |
| Lusignan | town | 6.7992 | -58.0374 |
| Mabura Hill | town | 5.2958 | -58.6974 |
| Mahaica | town | 6.6825 | -57.9230 |
| Mahaicony | town | 6.5727 | -57.8064 |
| Mahdia | town | 5.2821 | -59.1495 |
| Mamirpawa | town | 1.9494 | -59.7372 |
| Mibikuri | town | 6.1091 | -57.2912 |
| Mocha | town | 6.7409 | -58.1553 |
| Monkey Mountain | town | 4.4539 | -59.6033 |
| Morikaibai | town | 6.0960 | -57.9529 |
| Nabaclis | town | 6.7549 | -57.9779 |
| No. 17 Bohemia | town | 6.2891 | -57.4565 |
| No. 34 or Tarlogie | town | 6.1705 | -57.2325 |
| No. 39 or Eversham | town | 6.1328 | -57.2120 |
| No. 47 or Rising Sun | town | 6.0806 | -57.1910 |
| No. 5 or Albion | town | 6.2726 | -57.3771 |
| No. 54 or Union | town | 6.0320 | -57.1744 |
| No. 6 | town | 6.2554 | -57.5444 |
| No. 8 | town | 6.3327 | -57.5693 |
| Normandia | town | 3.8792 | -59.6293 |
| Orealla | town | 5.3128 | -57.3417 |
| Paramakatoi | town | 4.6987 | -59.7115 |
| Parika | town | 6.8594 | -58.4234 |
| Paruima | town | 5.8117 | -61.0608 |
| Perth | town | 6.5546 | -57.8007 |
| Peters Hall | town | 6.7646 | -58.1783 |
| Pipillipai | town | 5.3600 | -60.3732 |
| Plaisance | town | 6.8204 | -58.0916 |
| Port Kaituma | town | 7.7296 | -59.8853 |
| Port Mourant | town | 6.2514 | -57.3512 |
| Queenstown | town | 7.1946 | -58.4915 |
| Rockstone | town | 5.9912 | -58.5374 |
| Rose Hall | town | 6.2541 | -57.3560 |
| Rosignol | town | 6.2746 | -57.5388 |
| Sand Creek / Soburun | town | 2.9934 | -59.5211 |
| Sisters | town | 6.1771 | -57.5511 |
| Soesdyke | town | 6.5436 | -58.2357 |
| Sparta | town | 6.8347 | -58.4523 |
| St. Cuthbert's Mission | town | 6.3650 | -58.0904 |
| Stewartville | town | 6.8736 | -58.2971 |
| Suddie | town | 7.1091 | -58.4783 |
| Supenaam | town | 6.9721 | -58.5165 |
| Timehri | town | 6.5109 | -58.2477 |
| Toka | town | 3.9064 | -59.3845 |
| Tor Bagotville | town | 6.7569 | -58.2029 |
| Triumph | town | 6.8094 | -58.0558 |
| Vergenogen | town | 6.8771 | -58.3556 |
| Vriesland | town | 6.6896 | -58.1956 |
| Waramadong | town | 5.8068 | -60.7692 |
| Windsor Forrest | town | 6.8464 | -58.2368 |
| Woodley Park | town | 6.3612 | -57.5852 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
