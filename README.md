# World courts

The world's courts, each at its seat, by tier and the years it sat (1867-2026): **114,462 rows in 216 countries and territories**, standing for 148,840 courts sitting in 2026.

The list behind the [world law map](https://lexifina.com/watch/global-law/timeline), held against each country's official count of each kind of court: **99.3 % of the 103,734 courts with professional judges are listed** (in 160 countries, 99.5 % or more), and 87.5 % of the 36,756 lay and community courts (justices of the peace, village, customary and other local courts; Uganda's 83,082 village council courts, which no list names, left out). About 89 % of the seats added from the seat tables checked out: see [Accuracy](#accuracy).

| Sitting in 2026 | Courts |
|---|---|
| Highest courts (supreme, constitutional, cassation; the top court of each state or province; international) | 890 |
| Appeal courts | 3,781 |
| Trial and specialised courts (first instance) | 144,169 |
| *of all tiers: professional judges* | 114,197 |
| *lay or community judges* | 31,807 |
| *not matched to a kind of court* | 2,836 |

| Continent | Courts sitting in 2026 |
|---|---|
| Africa | 20,355 |
| Asia | 31,361 |
| Europe | 27,734 |
| North America | 29,932 |
| South America | 37,258 |
| Oceania | 2,167 |
| International | 33 |

## Files

- [`data/courts.csv`](data/courts.csv): every court, one row each, or one row for several courts of one kind at one seat (`courts_here`).
- [`data/countries/`](data/countries): the same rows, one file per country.
- [`data/courts.geojson`](data/courts.geojson): points for maps (the rows with coordinates).
- [`data/coverage.csv`](data/coverage.csv): per country, the official counts of courts with professional and with lay or community judges, and how many are listed.
- [`data/kinds.csv`](data/kinds.csv): each country's kinds of court (and each US, Argentine, Australian, Canadian and Nigerian state's or province's), the official count of each, how many are listed, and the page the count came from.
- [`data/removed.csv`](data/removed.csv): rows taken out in Stage 5, and why.

| Column | |
|---|---|
| `id` | stable id (Wikidata id where the court has one) |
| `country_code`, `country`, `continent` | ISO 3166 code of the country the seat is in today (`XX` = international) |
| `name`, `native_name` | English name as commonly used; native name where known |
| `tier` | `highest`, `appeal` or `trial` |
| `type` | the kind of court |
| `judges` | `professional`, or `lay or community` (justices of the peace without legal training, village, customary and local council courts); empty where the row fits no kind of court |
| `row_type` | `court`: one court. `courts`: several courts of one kind at one seat, their own names not known. `numbered`: one of several courts of a kind in a town, its own name not known ("District Court, Vienna No. 12"). `seat`: a branch, division or sitting of a court. `courthouse`: a building courts sit in |
| `courts_here` | how many courts the row counts for: 1 for a court, the number for `courts`; a `seat` counts 1 only where the law counts it as a court, a `courthouse` 0 |
| `seat`, `region`, `latitude`, `longitude` | the town it sits in |
| `from`, `to` | years it sat (`to` empty: still sits) |
| `sitting_2026` | `yes` / `no` |
| `source_type`, `source_url` | where the row comes from; for counted rows, the page the official count came from |
| `wikidata`, `website` | |
| `note` | why a row was corrected (a reform that ended the court, a seat taken from its name) or how it was placed |

## Sources

| Source type | Rows |
|---|---|
| court sweep: compiled list without a source page, confirmed twice or by local checks | 45,065 |
| seat table without a source page, checked against the official count | 22,211 |
| list compiled from Wikidata and court-system sources | 20,661 |
| official or reference list | 15,281 |
| statute: one court per municipality (GeoNames municipalities) | 7,690 |
| search of official pages: courts named | 1,425 |
| search of official pages: named list checked against the official count | 761 |
| case-law collection (decisions on record) | 716 |
| official count, one court per county, district, state or province (GeoNames seats) | 636 |
| OpenStreetMap courthouse | 16 |

- **Official or reference lists**: each country's judiciary or ministry list of courts, the law that sets the courts and their seats, the Council of Europe's CEPEJ data, the Federal Judicial Center's Judiciaries Worldwide; `source_url` names the list.
- **Wikidata and court-system sources**: courts with a Wikidata item and the court-system structure of each country.
- **Case-law collections**: courts whose decisions Lexifina publishes.
- **Court sweep** (Stages 1-3): courts compiled without a source page, country by country, region by region and district by district, kept only if a second pass or local checks confirmed them: the seat is a real town of that country (GeoNames) and the court is not listed already under another name, language or tier.
- **Search of official pages** (Stages 4-5): the official count of each kind of court, and named lists of courts, from the judiciary's own pages and the laws that set the courts.
- **Seat table** (Stage 5): for each kind of court, the towns it sits in and how many sit in each, compiled without a source page, added only up to the official count and only where the list held fewer at that town. **Not from an official list**: check a row before relying on it.
- **Official count, one per county, district, state or province**: where a kind's official count equals the number of a country's counties or provinces, one court at each one's seat (GeoNames).
- **Statute**: Spain's justices of the peace (Ley Orgánica del Poder Judicial, art. 99.1: a Juzgado de Paz in each municipality without a court of first instance), from GeoNames' municipalities.
- Seats and coordinates: [GeoNames](https://www.geonames.org/) (CC BY 4.0) and Wikidata (CC0); 16 rows from OpenStreetMap (ODbL).

Years: where a court's own founding year is unknown, `from` is the year its kind of court was established in that country.

## Coverage

Each country's official number of each kind of court in 2026 ([`data/kinds.csv`](data/kinds.csv), with the page each count came from), found on the judiciary's pages and the laws that set the courts, and counted as that country's law counts them: Turkey's and Colombia's numbered courts count one each; India's and Pakistan's subordinate courts are counted by judge post (23,820 and 2,650) and left out of the totals; Brazil's electoral zones are not courts. A kind's listed courts are the rows that fit it, without copies, plus the seats added for it, up to its count.

| | Official count | Listed | |
|---|---|---|---|
| Courts with professional judges | 103,734 | 103,050 | 99.3 % |
| Lay and community courts (without Uganda's village council courts) | 36,756 | 32,164 | 87.5 % |

Listed is capped at each kind's count. The rows themselves count 10,834 more courts with professional judges than the official totals (5,078 in the United States, 1,087 in Brazil): a row beyond its kind's count stays unless it is shown to be a copy, and India's and Pakistan's subordinate courts, counted by judge post, are outside the totals.

| Countries, by courts with professional judges listed | |
|---|---|
| 99.5 % or more | 160 |
| 90-99.5 % | 30 |
| 50-90 % | 24 |
| below 50 % | 1 |

Largest gaps (courts with professional judges):

| Country | Listed | Official count | Covered |
|---|---|---|---|
| Russia | 10,091 | 10,265 | 98.3 % |
| Mexico | 4,107 | 4,234 | 97.0 % |
| Uganda | 405 | 505 | 80.2 % |
| Turkey | 10,551 | 10,630 | 99.3 % |
| Argentina | 4,576 | 4,613 | 99.2 % |
| Haiti | 196 | 212 | 92.5 % |
| Belgium | 239 | 254 | 94.1 % |
| Guyana | 17 | 29 | 58.6 % |
| Mauritania | 72 | 84 | 85.7 % |
| Cameroon | 175 | 184 | 95.1 % |
| Nigeria | 1,969 | 1,978 | 99.5 % |
| South Africa | 828 | 836 | 99.0 % |
| Aland Islands | 2 | 8 | 25.0 % |
| Benin | 38 | 43 | 88.4 % |
| New Zealand | 9 | 12 | 75.0 % |

## Accuracy

The rows added in Stage 5 were spot-checked against official pages: 20 added seats at random in each of the 50 countries with the most added (1,000 seats). Of the 353 a quick search settled, 342 (96.9 %) hold a court of that kind; 200 of the unsettled were searched again, and 116 of the 138 then settled (84.1 %) do. If the seats still unsettled are like the rest, about 89 % of the added seats are right. Where the court exists, the number of such courts at the town agreed, or was within one, 91.5 % of the time. Two kinds whose seats the checks mostly rejected have no added rows (Uganda's Grade II magistrates' courts, which are being phased out, and Mexico's federal collegiate appeal courts).

Older rows: Stage 4's web check of 9,574 rows found 23 % failing, mostly over what a row is, not whether the court exists. Stage 5 gives every row a `row_type`, makes plural names singular, takes seats from the court's name, ends courts closed by reforms (Sweden's city courts in 1971, Italy's 2013 judicial map, France's 2020 merger into tribunaux judiciaires), and removes copies: a second row for a court already listed at its town, where the town holds more rows than the seat table has courts and the rows share their distinguishing words. About 26 of 30 removals in a sample were copies, so [`data/removed.csv`](data/removed.csv) also holds a few real courts.

## Stages

1. **First list** (29 Nov 2026). The courts of the world law map: highest and appeal courts of every country, first-instance courts from national court lists, Wikidata and court-system sources, international courts, and a first court sweep (12,393 courts).
2. **Second sweep** (29 Nov 2026). The gaps left after the first sweep, region by region and kind by kind: 14,788 more courts (court sweep, local checks), among them US county and municipal courts, Russia's city district courts, garrison military courts and justices of the peace (one entry per town), Turkey's and Iran's first-instance courts, and Mexico's state courts.
3. **Every district checked** (29 Nov 2026). Each kind of first-instance court checked against every district, county and municipality (GeoNames districts where a country has 50 or more, else towns of 5,000 or more: 51,379 units in 162 countries): 20,437 more courts (court sweep). Ids made unique: 39 ids had been shared by 163 rows; a shared id now ends in a short hash, and every other id is unchanged.
4. **Official counts** (29 Nov 2026). Country by country: the official number of each kind of court, from the judiciary's own pages and the laws that set the courts, then the courts still missing named from those pages: 1,472 more courts. Samples of 20 rows per country checked against the web: 23 % of 9,574 checked rows failed, mostly over what a row is (a seat of one court, a court that has closed, a numbered placeholder, a grouping of case law); Stage 5 corrects them.
5. **Every country against its official count** (29 Nov 2026). Each country's courts held kind by kind against the official counts (3,155 kinds of court, among them each US, Argentine, Australian, Canadian and Nigerian state's or province's own), counted as its law counts them. Corrected: 1,873 plural names made singular, 1,221 seats taken from the court's name, 154 courts ended by reforms, and every row given a `row_type` (9,004 numbered, 2,670 seats of a court, 233 courthouses). Removed ([`data/removed.csv`](data/removed.csv)): 2,966 copies of a court already listed at its town, 79 groupings of case law, 70 rows no kind of court fits. Added: 31,298 rows standing for 71,477 courts: each kind's missing seats from seat tables (62,304 courts), named lists found on official pages (847, mostly Tanzania's primary courts), one court per county or province where the count says so (636), and Spain's 7,690 justices of the peace from the statute. Listed now: 99.3 % of the 103,734 courts with professional judges; the added seats are about 89 % right by a web check of 1,000.

## Licence

Data: [CC BY 4.0](LICENSE). Attribution: Lexifina; GeoNames (CC BY 4.0); Wikidata (CC0); OpenStreetMap contributors (ODbL) for the rows marked OpenStreetMap.

Corrections are welcome: open an issue or a pull request with the court, its seat and a source.
