# World courts

The world's courts, each at its seat, by tier and the years it sat (1867-2026): **86,279 courts in 216 countries and territories**, 82,629 of them sitting in 2026.

The list behind the [world law map](https://lexifina.com/watch/global-law/timeline). It is not finished: see [Coverage](#coverage).

| Sitting in 2026 | Courts |
|---|---|
| Highest courts (supreme, constitutional, cassation; the top court of each state or province; international) | 769 |
| Appeal courts | 2,607 |
| Trial and specialised courts (first instance) | 79,253 |

| Continent | Courts sitting in 2026 |
|---|---|
| Africa | 6,873 |
| Asia | 19,295 |
| Europe | 19,397 |
| North America | 25,961 |
| South America | 10,702 |
| Oceania | 368 |
| International | 33 |

## Files

- [`data/courts.csv`](data/courts.csv): every court, one row each.
- [`data/countries/`](data/countries): the same rows, one file per country.
- [`data/courts.geojson`](data/courts.geojson): points for maps.
- [`data/coverage.csv`](data/coverage.csv): courts listed per country against its estimated total.

| Column | |
|---|---|
| `id` | stable id (Wikidata id where the court has one) |
| `country_code`, `country`, `continent` | ISO 3166 code of the country the seat is in today (`XX` = international) |
| `name`, `native_name` | English name as commonly used; native name where known |
| `tier` | `highest`, `appeal` or `trial` |
| `type` | civil and criminal, administrative, labour, constitutional, military ... |
| `seat`, `region`, `latitude`, `longitude` | the town it sits in |
| `from`, `to` | years it sat (`to` empty: still sits) |
| `sitting_2026` | `yes` / `no` |
| `source_type`, `source_url` | where the row comes from |
| `wikidata`, `website` | |

## Sources

| Source type | Courts |
|---|---|
| court sweep: compiled list without a source page, confirmed twice or by local checks | 47,618 |
| list compiled from Wikidata and court-system sources | 21,050 |
| official or reference list | 15,281 |
| search of official pages: courts named (round 4) | 1,472 |
| case-law collection (decisions on record) | 842 |
| OpenStreetMap courthouse | 16 |

- **Official or reference lists**: each country's judiciary or ministry list of courts, the law that sets the courts and their seats, the Council of Europe's CEPEJ data, the Federal Judicial Center's Judiciaries Worldwide; `source_url` names the list.
- **Wikidata and court-system sources**: courts with a Wikidata item and the court-system structure of each country.
- **Case-law collections**: courts whose decisions Lexifina publishes.
- **court sweep**: courts named by a compiled list (a search) from its own knowledge, in sweeps country by country and region by region, then kept only if a second call confirmed them, the seat is a real town of that country (GeoNames) and the court is not already listed under another name, language or tier. **Not from an official list**: check before relying on one.
- Seats and coordinates: [GeoNames](https://www.geonames.org/) (CC BY 4.0) and Wikidata (CC0); 16 rows from OpenStreetMap (ODbL).

Years: where a court's own founding year is unknown, `from` is the year its kind of court was established in that country.

## Coverage

89.0 % of the world's courts sitting in 2026, against an estimated 78,107. The estimate is each country's court system as its official numbers count it (official numbers of each kind of court; mostly "medium" confidence), so it is a guide, not a census.

| Countries | |
|---|---|
| 95 % or more of their estimated total | 150 |
| 80-95 % of their estimated total | 28 |
| 50-80 % of their estimated total | 25 |
| below 50 % of their estimated total | 19 |

Largest gaps:

| Country | Listed | Estimated | Covered |
|---|---|---|---|
| Brazil | 5,378 | 7,295 | 74 % |
| Russia | 8,749 | 10,156 | 86 % |
| Tanzania | 354 | 1,202 | 29 % |
| Mexico | 3,801 | 4,541 | 84 % |
| India | 1,858 | 2,539 | 73 % |
| Zambia | 171 | 543 | 31 % |
| Pakistan | 693 | 976 | 71 % |
| Sierra Leone | 81 | 312 | 26 % |
| Afghanistan | 248 | 433 | 57 % |
| Iran | 873 | 1,041 | 84 % |
| Maldives | 42 | 194 | 22 % |
| Liberia | 47 | 169 | 28 % |
| Myanmar | 362 | 478 | 76 % |
| Paraguay | 267 | 374 | 71 % |
| Burundi | 59 | 150 | 39 % |

## Stages

1. **First list** (29 Nov 2026). The courts of the world law map: highest and appeal courts of every country, first-instance courts from national court lists, Wikidata and court-system sources, international courts, and a first court sweep (12,393 courts).
2. **Second sweep** (29 Nov 2026). The gaps left after the first sweep, region by region and kind by kind: 14,788 more courts (court sweep, local checks), among them US county and municipal courts, Russia's city district courts, garrison military courts and justices of the peace (one entry per town), Turkey's and Iran's first-instance courts, and Mexico's state courts.
3. **Every district checked** (29 Nov 2026). Each kind of first-instance court checked against every district, county and municipality (GeoNames districts where a country has 50 or more, else towns of 5,000 or more: 51,379 units in 162 countries): 20,437 more courts (court sweep). Ids made unique: 39 ids had been shared by 163 rows; a shared id now ends in a short hash, and every other id is unchanged.
4. **Official counts** (29 Nov 2026). Country by country: the official number of each kind of court, from the judiciary's own pages and the laws that set the courts, then the courts still missing named from those pages: 1,472 more courts. Samples of 20 rows per country checked against the web: 23 % of 9,574 checked rows failed, mostly over what a row is (a seat of one court, a court that has closed, a numbered placeholder, a grouping of case law); Stage 5 corrects them.
5. **Next: every country against its official count** (planned). Each country's list held kind by kind against the official counts: rows corrected, copies removed, missing seats added.

## Licence

Data: [CC BY 4.0](LICENSE). Attribution: Lexifina; GeoNames (CC BY 4.0); Wikidata (CC0); OpenStreetMap contributors (ODbL) for the rows marked OpenStreetMap.

Corrections are welcome: open an issue or a pull request with the court, its seat and a source.
