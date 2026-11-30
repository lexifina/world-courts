# World courts

Every court sitting in 2026 and the places it sits, in 237 countries and territories: **145,683 courts**, each counted once as its country's law counts it, and 19,750 other places where they sit, each linked to its court. With the years each sat (1867-2026).

- **98.9 %** of the 103,476 courts with professional judges are listed (149 countries at 99.5 % or more), and 87.5 % of the 36,756 lay and community courts.
- **77.8 %** of the 22,654 other places that official lists give for courts sitting in several towns.
- 119,708 rows have a position: 11,994 at the court's building (from official lists), the rest at its town.

| Sitting in 2026 | Courts | with lay or community judges |
|---|---|---|
| Highest courts of a country | 519 | 0 |
| Highest courts of a state or province | 329 | 0 |
| Appeal courts | 3,727 | 1 |
| First-instance courts | 67,247 | 161 |
| Lower courts (justices of the peace, magistrates', municipal, police, village and customary courts) | 73,815 | 31,635 |
| International courts | 46 | 0 |

## Files

- [`data/courts.csv`](data/courts.csv), and the same rows per country in [`data/countries/`](data/countries); [`data/courts.geojson`](data/courts.geojson) for maps.
- [`data/kinds.csv`](data/kinds.csv): each country's kinds of court, the official count of each with its source, how many are listed, and the places each sits.
- [`data/coverage.csv`](data/coverage.csv): the same per country. [`data/removed.csv`](data/removed.csv): rows taken out, and why.

| Column | |
|---|---|
| `id` | stable id (the Wikidata id where there is one) |
| `country_code`, `country`, `continent` | ISO 3166 code of the territory the court sits in (`XX`: international) |
| `name`, `native_name`, `type` | English and native name; the kind of court |
| `level`, `jurisdiction`, `judges` | see [Taxonomy](#taxonomy) (`tier` is the older three-way split) |
| `row_type`, `courts_here` | `court` (counts 1), `courts` (several unnamed courts of one kind at one seat), `numbered` (1), `seat` (another place a court sits, 0), `courthouse` (0) |
| `court_id` | for a `seat`, the `id` of its court |
| `seat`, `region`, `latitude`, `longitude` | the town; the building's position where an official list gives it, else the town's |
| `address`, `postcode`, `address_source` | from the official list named |
| `from`, `to`, `sitting_2026` | the years it sat |
| `source_type`, `source_url` | where the row comes from |
| `wikidata`, `website`, `note` | |

## Sources

| Source | Rows |
|---|---|
| Court sweep: courts compiled without a source page, kept when confirmed twice or by local checks | 43,019 |
| Official lists, directories, datasets and statutes | 27,226 |
| Seat tables without a source page, added only up to each kind's official count | 21,898 |
| Wikidata and court-system sources | 20,649 |
| China's National People's Tribunal Information Network (Supreme People's Court) | 10,580 |
| Official pages found by search | 6,443 |
| Case-law collections | 708 |
| Other (OpenStreetMap, PacLII, seats taken from a court name) | 229 |

Every row names its own source in `source_type` and `source_url`. Towns and their positions: [GeoNames](https://www.geonames.org/) (CC BY 4.0).

## Coverage

Each kind of court is held against its official count, from the judiciary's pages and the laws that set the courts, counted as that country's law counts them ([`data/kinds.csv`](data/kinds.csv)).

| | Official count | Listed | |
|---|---|---|---|
| Courts with professional judges | 103,476 | 102,358 | 98.9 % |
| Lay and community courts (without Uganda's village council courts) | 36,756 | 32,156 | 87.5 % |

Largest gaps: Mexico (3,975 of 4,234), Russia (10,082 of 10,265), Uganda (405 of 505), South Africa (751 of 836), Turkey (10,552 of 10,630).

## Seats

A court is counted once, however many towns it sits in: England and Wales's County Court is one court with some 140 hearing centres. Its other towns are `seat` rows with its `id` in `court_id`, so maps show every place while counts stay by court. 17,615 of the 22,654 other places in the official lists are listed (77.8 %). Largest gaps: United States (1,694 of 3,164), South Africa (16 of 765), Canada (541 of 1,224), Australia (655 of 1,045), Nigeria (79 of 415).

## Taxonomy

| `level` | |
|---|---|
| `highest` | top court of a country: supreme courts, courts of cassation, constitutional courts and councils, and the top administrative, labour, tax or military court where a country has one |
| `highest, state or province` | top court of a state, province, canton, emirate or other part of a federal country (US state supreme courts, German state constitutional courts, Brazilian state courts of justice) |
| `appeal` | courts that hear appeals from first-instance courts (courts of appeal, high courts of second instance, appellate tribunals) |
| `first instance` | first-instance courts with full jurisdiction in their field: the ordinary district, regional, county or circuit court and the specialised courts at that level |
| `lower` | first-instance courts for minor cases, below the ordinary first-instance court: justices of the peace, magistrates', municipal, police and small-claims courts, and village, customary and other community courts |
| `international` | courts of international organisations and treaties, and hybrid international courts |

`jurisdiction`, what a court hears: `general`, `civil`, `criminal`, `constitutional and human rights`, `administrative`, `tax`, `labour and social`, `commercial`, `family and juvenile`, `military`, `religious`, `customary and community`, `electoral`, `several specialised`, `other`, `unclassified`. Levels follow the Council of Europe's CEPEJ categories. Each kind of court is classified by rules on its names, a few by hand; a spot check of 100 random kinds found 90 right.

## Accuracy

- Seats added from seat tables (Stage 5): about 89 % right in a check of 1,000.
- Copies: each matching rule removed 95 % or more true copies in hand checks.
- Stage 8 changes: 90 % of a random sample right.

## Stages

1. **First list** (29 Nov 2026): 49,582 courts from national court lists, Wikidata, court-system sources and a first sweep.
2. **Second sweep** (29 Nov 2026): 14,788 more courts, region by region and kind by kind.
3. **Every district checked** (29 Nov 2026): each kind of first-instance court against every district: 20,437 more courts.
4. **Official counts** (29 Nov 2026): each kind's official count from the judiciary's pages; 1,472 more courts.
5. **Every country against its official count** (29 Nov 2026): every kind held against its count: 71,477 more courts; row types; copies removed.
6. **No copies, every court at its place** (30 Nov 2026): 1,584 copies removed; `level` and `jurisdiction`; places and addresses from official directories.
7. **Three more lists checked** (30 Nov 2026): courts-db, the UK's court locations and ipfs_world_courts: 969 courts added.
8. **Every place each court sits** (30 Nov 2026): a court counted once; its other towns are `seat` rows linked by `court_id`.
9. **Every physical place a court sits** (30 Nov 2026): China's people's tribunals and official location lists of some 40 countries; building positions.

## Licence

Data: [CC BY 4.0](LICENSE). Attribution: Lexifina; GeoNames (CC BY 4.0); Wikidata (CC0); OpenStreetMap contributors (ODbL) for rows marked OpenStreetMap; Free Law Project courts-db (BSD-2-Clause); Open Government Licence v3.0 (UK court locations); and the official lists named in `source_type` and `address_source`.

Corrections are welcome: open an issue or a pull request with the court, its seat and a source.