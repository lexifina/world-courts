# World courts

The world's courts, each at its seat, by tier and the years it sat (1867-2026): **64,370 courts in 216 countries and territories**, 60,720 of them sitting in 2026.

The list behind the [world law map](https://lexifina.com/watch/global-law/timeline). It is not finished: see [Coverage](#coverage).

| Sitting in 2026 | Courts |
|---|---|
| Highest courts (supreme, constitutional, cassation; the top court of each state or province; international) | 739 |
| Appeal courts | 2,555 |
| Trial and specialised courts (first instance) | 57,426 |

| Continent | Courts sitting in 2026 |
|---|---|
| Africa | 5,404 |
| Asia | 17,463 |
| Europe | 13,840 |
| North America | 15,235 |
| South America | 8,459 |
| Oceania | 286 |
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
| court sweep: compiled list without a source page, confirmed twice or by local checks | 27,181 |
| list compiled from Wikidata and court-system sources | 21,050 |
| official or reference list | 15,281 |
| case-law collection (decisions on record) | 842 |
| OpenStreetMap courthouse | 16 |

- **Official or reference lists**: each country's judiciary or ministry list of courts, the law that sets the courts and their seats, the Council of Europe's CEPEJ data, the Federal Judicial Center's Judiciaries Worldwide; `source_url` names the list.
- **Wikidata and court-system sources**: courts with a Wikidata item and the court-system structure of each country.
- **Case-law collections**: courts whose decisions Lexifina publishes.
- **court sweep**: courts named by a compiled list (a search) from its own knowledge, in sweeps country by country and region by region, then kept only if a second call confirmed them, the seat is a real town of that country (GeoNames) and the court is not already listed under another name, language or tier. **Not from an official list**: check before relying on one.
- Seats and coordinates: [GeoNames](https://www.geonames.org/) (CC BY 4.0) and Wikidata (CC0); 16 rows from OpenStreetMap (ODbL).

Years: where a court's own founding year is unknown, `from` is the year its kind of court was established in that country.

## Coverage

73.0 % of the world's courts sitting in 2026, against an estimated 78,107. The estimate is each country's court system as its official numbers count it (official numbers of each kind of court; mostly "medium" confidence), so it is a guide, not a census.

| Countries | |
|---|---|
| 95 % or more of their estimated total | 102 |
| 80-95 % of their estimated total | 52 |
| 50-80 % of their estimated total | 43 |
| below 50 % of their estimated total | 25 |

Largest gaps:

| Country | Listed | Estimated | Covered |
|---|---|---|---|
| United States | 10,550 | 15,389 | 69 % |
| Russia | 5,925 | 10,156 | 58 % |
| Brazil | 3,719 | 7,295 | 51 % |
| Mexico | 2,143 | 4,541 | 47 % |
| Tanzania | 284 | 1,202 | 24 % |
| India | 1,812 | 2,539 | 71 % |
| Zambia | 171 | 543 | 31 % |
| China | 3,318 | 3,650 | 91 % |
| Pakistan | 677 | 976 | 69 % |
| Sierra Leone | 24 | 312 | 8 % |
| Iran | 806 | 1,041 | 77 % |
| Afghanistan | 219 | 433 | 51 % |
| Yemen | 143 | 309 | 46 % |
| Maldives | 42 | 194 | 22 % |
| Myanmar | 326 | 478 | 68 % |

## Stages

1. **First list** (29 Nov 2026). The courts of the world law map: highest and appeal courts of every country, first-instance courts from national court lists, Wikidata and court-system sources, international courts, and a first court sweep (12,393 courts).
2. **Second sweep** (29 Nov 2026). The gaps left after the first sweep, region by region and kind by kind: 14,788 more courts (court sweep, local checks), among them US county and municipal courts, Russia's city district courts, garrison military courts and justices of the peace (one entry per town), Turkey's and Iran's first-instance courts, and Mexico's state courts.
3. **Next: every district on Earth** (planned). Each kind of court checked against every district, county and municipality (GeoNames' 47,752 units), so that no court depends on being remembered; each country then gets a coverage status: complete, partial or unknown.

## Licence

Data: [CC BY 4.0](LICENSE). Attribution: Lexifina; GeoNames (CC BY 4.0); Wikidata (CC0); OpenStreetMap contributors (ODbL) for the rows marked OpenStreetMap.

Corrections are welcome: open an issue or a pull request with the court, its seat and a source.
