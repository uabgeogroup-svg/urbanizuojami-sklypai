# GEO GROUP – ž. ū. sklypai urbanizuojamose teritorijose

Žemėlapis: **https://uabgeogroup-svg.github.io/urbanizuojami-sklypai/**

Randa žemės ūkio paskirties sklypus (RC `pask_tipas = 610`), patenkančius į bendrųjų planų urbanizuotas / urbanizuojamas zonas, ir apskaičiuoja, kokia sklypo dalis (%) yra zonoje.

* Vilniaus m. BP (2021, T00086338) – `atviras.vplanas.lt … Bendrasis_planas/MapServer/11`, laukas `FUNKC_ZON` (U_… zonos).
* Vilniaus r. BP (2009, T00049272) – `tpdr.planuojustatau.lt … sprendiniai/MapServer/208`, laukas `NR` (U, Ug …).
* Sklypai – RC atviri duomenys `maps.planuojustatau.lt/arcgis/rest/services/map/sklypai/MapServer/0`.

Miesto BP zonos taikomos tik Vilniaus m. sav. sklypams, rajono – tik Vilniaus r. sav. sklypams.
Eksportas: .xlsx, .geojson, .kml, .csv. Vienas HTML failas, be serverio.

Preliminari analizė pagal viešus duomenis – prieš sprendimus tikrinti galiojančius TPD ir NTR duomenis.

## v1.5 (2026-12-11) – rajono dalių bendrieji planai iš brėžinių
- `data/uz_zones.json` – „U“ zonų BP (T00084195, 2019) funkcinės zonos, atpažintos iš skenuotų „1 priedo“ lapų (4 lapai) pagal spalvas; georeferencija pagal koordinačių tinklelio žymes, ribų tikslumas ~5–10 m. TI ir TK (inžinerinė infrastruktūra) atskirai neatpažįstamos.
- `data/sud_zones.json` – Sudervės ZRg BP (T00081261, 2017) funkcinės zonos iš vektorinio funkcinio zonavimo brėžinio (lapai 1–3); georeferencija pagal TPDR plano ribą.
- Šių planų teritorijoje (kai > 50 % sklypo) 2009 m. rajono BP zonos paieškoje nenaudojamos.
- `img/` – brėžinių sluoksniai: U zonų BP, Sudervės BP, Vilniaus r. vandens tiekimo ir nuotekų tvarkymo specialusis planas (pagrindinis brėžinys, prioritetai, aglomeracijos), U zonų BP reglamentų lentelė.
- Nemenčinės BP (2015) neįtrauktas: TPDR neturi jo ribos, o PDF be koordinačių – reikia kitų atskaitos taškų.
