# World courts

Every court sitting in 2026 and the places it sits, in 237 countries and territories: **150,204 courts**, each counted once as its country's law counts it, and 20,394 other places where they sit, each linked to its court. With the years each sat (1867-2026).

- **98.9 %** of the 103,476 courts with professional judges are listed (148 countries at 99.5 % or more), and 99.9 % of the 36,756 courts whose judges are not lawyers (justices of the peace, village and customary courts, set up by law).
- **78.0 %** of the 22,654 other places that official lists give for courts sitting in several towns.
- 128,893 rows have a position: 37,409 at the court's building from official lists, and more at their building in three separate files: 11,784 official addresses geocoded ([`data/buildings_geocoded.csv`](data/buildings_geocoded.csv)), 33,146 at an OpenStreetMap courthouse ([`data/buildings_odbl.csv`](data/buildings_odbl.csv)) and 16,748 at an Overture Maps courthouse ([`data/buildings_overture.csv`](data/buildings_overture.csv)); the rest at the town; [`data/building_gaps.csv`](data/building_gaps.csv) says, for each of those, why no open source gives its building.

| Sitting in 2026 | Courts | of them with judges who are not lawyers |
|---|---|---|
| Highest courts of a country | 519 | 0 |
| Highest courts of a state or province | 329 | 0 |
| Appeal courts | 3,726 | 1 |
| First-instance courts | 67,223 | 161 |
| Lower courts (justices of the peace, magistrates', municipal, police, village and customary courts) | 78,361 | 36,189 |
| International courts | 46 | 0 |

## Files

- [`data/courts.csv`](data/courts.csv), and the same rows per country in [`data/countries/`](data/countries); [`data/courts.geojson`](data/courts.geojson) for maps.
- [`data/kinds.csv`](data/kinds.csv): each country's kinds of court, the official count of each with its source, how many are listed, and the places each sits.
- [`data/coverage.csv`](data/coverage.csv): the same per country. [`data/removed.csv`](data/removed.csv): rows taken out, and why.
- [`data/buildings_odbl.csv`](data/buildings_odbl.csv): the courthouse building of 33,146 rows we place at their town (join on `id`; `how` says whether the courthouse carries the court's name or is the town's only known courthouse), from endomorphosis/world_courts, and addresses geocoded with Nominatim on OpenStreetMap data where no national open geocoder exists. **ODbL 1.0**, unlike the rest.
- [`data/buildings_overture.csv`](data/buildings_overture.csv): the same from Overture Maps places classed as courthouses, for 16,748 rows (`how` also says when the courthouse was picked among several in the town by name and address), and the town or city hall for local courts that sit there (municipal, mayor's, town and village courts; `how` says so). **CDLA-Permissive-2.0** (a few rows Apache-2.0, named in `source`).
- [`data/buildings_geocoded.csv`](data/buildings_geocoded.csv): the position of 11,784 rows' official addresses from national open geocoders (US Census Bureau, CartoCiudad, Base Adresse Nationale, PDOK), and the town hall of Spain's justices of the peace from CartoCiudad (they sit in premises the municipality provides), named in `source` and `how`. In all three files, `how` also marks addresses published for the court on its own or the judiciary's page, and courts placed in the courthouse their town's other courts of the same kind use.
- [`data/building_gaps.csv`](data/building_gaps.csv): every sitting court, group of courts or officially counted court still without a building position, with `presences` (how many courts or places the line stands for) and `reason` (why no open source gives the building).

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
| Official lists, directories, datasets and statutes | 38,194 |
| Seat tables without a source page, added only up to each kind's official count | 21,264 |
| Wikidata and court-system sources | 20,650 |
| China's National People's Tribunal Information Network (Supreme People's Court) | 10,580 |
| Official pages found by search | 6,439 |
| Case-law collections | 708 |
| Other (OpenStreetMap, PacLII, seats taken from a court name) | 229 |

Every row names its own source in `source_type` and `source_url`. Towns and their positions: [GeoNames](https://www.geonames.org/) (CC BY 4.0).

## Coverage

Each kind of court is held against its official count, from the judiciary's pages and the laws that set the courts, counted as that country's law counts them ([`data/kinds.csv`](data/kinds.csv)).

| | Official count | Listed | |
|---|---|---|---|
| Courts with professional judges (lawyers) | 103,476 | 102,338 | 98.9 % |
| Courts with judges who are not lawyers | 36,756 | 36,710 | 99.9 % |

Courts with judges who are not lawyers are **official courts**: each is part of its country's court system, created by statute and given its powers by the legislature, like any other court. Most are justices of the peace and village or customary courts, whose judges are lay members of the community. Uganda's some 83,000 local council courts (Local Council Courts Act 2006) are left out of the count: no list names them. The largest:

| Country | Court | Set up by | Official count | Listed |
|---|---|---|---|---|
| Spain | justices of the peace | Ley Orgánica del Poder Judicial, art. 99 | 7,700 | 7,700 |
| Peru | lay peace courts | Ley de Justicia de Paz (Ley 29824) | 5,973 | 5,973 |
| Venezuela | communal peace courts | Ley Orgánica de la Jurisdicción Especial de la Justicia de Paz Comunal | 4,862 | 4,858 |
| Bangladesh | village court | Village Courts Act 2006 | 4,578 | 4,565 |
| Papua New Guinea | village court | Village Courts Act 1989 | 1,680 | 1,680 |
| South Africa | traditional courts | Traditional Courts Act 2022; Black Administration Act 1927 | 1,500 | 1,500 |


Largest gaps: Mexico (3,975 of 4,234), Russia (10,082 of 10,265), Uganda (405 of 505), South Africa (751 of 836), Turkey (10,552 of 10,630).

## Courts and places

A **court** is one court in law. A **place** is a town or building where a court sits. The two are counted apart:

- One court can sit in many places. England and Wales's County Court is **one court** with some **140 places** (hearing centres). Its main place is the `seat` of its row; each other place is a row of its own with `row_type` `seat`, counts 0 courts, and names its court in `court_id`.
- Many courts can share one place. A courthouse with a district court and a family court holds **two courts**, each with its own row.
- A row can stand for several courts. Where only the number of courts of one kind in a town is known, one row (`row_type` `courts`) counts them all in `courts_here`.

| | |
|---|---|
| Courts sitting in 2026 (the sum of `courts_here`) | 150,204 |
| Rows for courts | 115,652, of which 6,379 stand for 40,924 courts |
| Other places where courts sit (`seat` rows) | 20,394 |
| Other places the official lists give | 22,654, of which 78.0 % are listed |

Largest gaps in other places: United States (1,739 of 3,164), South Africa (16 of 765), Canada (541 of 1,224), Australia (656 of 1,045), Nigeria (79 of 415).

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

## Licence

Data: [CC BY 4.0](LICENSE). Attribution: Lexifina; GeoNames (CC BY 4.0); Wikidata (CC0); OpenStreetMap contributors (ODbL) for rows marked OpenStreetMap; Free Law Project courts-db (BSD-2-Clause); Open Government Licence v3.0 (UK court locations); and the official lists named in `source_type` and `address_source`. [`data/buildings_odbl.csv`](data/buildings_odbl.csv) is under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/): from endomorphosis/world_courts, © OpenStreetMap contributors. [`data/buildings_overture.csv`](data/buildings_overture.csv) is under the [CDLA-Permissive-2.0](https://cdla.dev/permissive-2-0/): © Overture Maps Foundation and its sources. [`data/buildings_geocoded.csv`](data/buildings_geocoded.csv): positions from the US Census Bureau geocoder (public domain), CartoCiudad (IGN/CNIG, CC BY 4.0), Base Adresse Nationale (Licence Ouverte 2.0) and PDOK (Kadaster, CC0).

Corrections are welcome: open an issue or a pull request with the court, its seat and a source.