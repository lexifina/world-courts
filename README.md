# World courts

The world's courts, each at its seat, by level, subject and the years it sat (1867-2026): **115,508 rows in 237 countries and territories**, standing for 147,623 courts sitting in 2026.

The list behind the [world law map](https://lexifina.com/watch/global-law/timeline), held against each country's official count of each kind of court: **99.1 % of the 103,476 courts with professional judges are listed** (in 151 countries, 99.5 % or more), and 87.5 % of the 36,756 lay and community courts (justices of the peace, village, customary and other local courts; Uganda's 83,082 village council courts, which no list names, left out). About 89 % of the seats added from the seat tables checked out: see [Accuracy](#accuracy).

| Sitting in 2026, by level | Courts | of them with lay or community judges |
|---|---|---|
| Highest courts of a country | 521 | 0 |
| Highest courts of a state or province | 328 | 0 |
| Appeal courts | 3,755 | 1 |
| First-instance courts | 69,026 | 161 |
| Lower courts (justices of the peace, magistrates', municipal, police, village and customary courts) | 73,947 | 31,637 |
| International courts | 46 | 0 |

Judges: 112,690 courts have professional judges, 31,799 lay or community judges; 3,134 are not matched to a kind of court. Definitions: [Taxonomy](#taxonomy).

| By subject (`jurisdiction`) | Courts | |
|---|---|---|
| general | 97,086 | 65.8 % |
| criminal | 11,499 | 7.8 % |
| customary and community | 11,365 | 7.7 % |
| civil | 7,421 | 5.0 % |
| family and juvenile | 5,277 | 3.6 % |
| several specialised | 3,996 | 2.7 % |
| labour and social | 3,987 | 2.7 % |
| administrative | 2,076 | 1.4 % |
| religious | 1,604 | 1.1 % |
| commercial | 963 | 0.7 % |
| military | 813 | 0.6 % |
| other | 780 | 0.5 % |
| tax | 306 | 0.2 % |
| electoral | 305 | 0.2 % |
| constitutional and human rights | 145 | 0.1 % |
| unclassified | 0 | 0.0 % |

| Continent | Courts sitting in 2026 |
|---|---|
| Africa | 19,727 |
| Asia | 31,339 |
| Europe | 26,821 |
| North America | 30,316 |
| South America | 37,232 |
| Oceania | 2,142 |
| International | 46 |

## Files

- [`data/courts.csv`](data/courts.csv): every court, one row each, or one row for several courts of one kind at one seat (`courts_here`).
- [`data/countries/`](data/countries): the same rows, one file per country.
- [`data/courts.geojson`](data/courts.geojson): points for maps (the rows with coordinates).
- [`data/coverage.csv`](data/coverage.csv): per country, the official counts of courts with professional and with lay or community judges, and how many are listed.
- [`data/kinds.csv`](data/kinds.csv): each country's kinds of court (and each US, Argentine, Australian, Canadian and Nigerian state's or province's), its level and jurisdiction, the official count of each, how many are listed, and the page the count came from.
- [`data/removed.csv`](data/removed.csv): rows taken out (copies of a court listed on another row, groupings of case law, rows that are not a court), and why.

| Column | |
|---|---|
| `id` | stable id (Wikidata id where the court has one) |
| `country_code`, `country`, `continent` | ISO 3166 code of the country or territory the seat is in today (`XX` = international): Aruba, Réunion and other territories with a code of their own under that code; Crimea and the other Russian-occupied parts of Ukraine under `UA`, Russian-established courts there marked in `note`. Official counts stay with the country that counts the court |
| `name`, `native_name` | English name as commonly used; native name where known |
| `tier` | `highest`, `appeal` or `trial` (kept as before; `level` splits it) |
| `level` | `highest`, `highest, state or province`, `appeal`, `first instance`, `lower` or `international`: see [Taxonomy](#taxonomy) |
| `jurisdiction` | the subject the court hears: `general` (civil and criminal), `civil`, `criminal`, `administrative`, `family and juvenile` ...: see [Taxonomy](#taxonomy) |
| `type` | the kind of court |
| `judges` | `professional`, or `lay or community` (justices of the peace without legal training, village, customary and local council courts); empty where the row fits no kind of court |
| `row_type` | `court`: one court. `courts`: several courts of one kind at one seat, their own names not known. `numbered`: one of several courts of a kind in a town, its own name not known ("District Court, Vienna No. 12"). `seat`: a branch, division or sitting of a court. `courthouse`: a building courts sit in |
| `courts_here` | how many courts the row counts for: 1 for a court, the number for `courts`; a `seat` counts 1 only where the law counts it as a court, a `courthouse` 0 |
| `seat`, `region`, `latitude`, `longitude` | the town it sits in; the building's position where an official directory gives it |
| `address`, `postcode`, `address_source` | the court's address, from the official directory named in `address_source` |
| `from`, `to` | years it sat (`to` empty: still sits) |
| `sitting_2026` | `yes` / `no` |
| `source_type`, `source_url` | where the row comes from; for counted rows, the page the official count came from |
| `wikidata`, `website` | |
| `note` | why a row was corrected (a reform that ended the court, a seat taken from its name) or how it was placed |

## Sources

| Source type | Rows |
|---|---|
| court sweep: compiled list without a source page, confirmed twice or by local checks | 43,339 |
| seat table without a source page, checked against the official count | 21,911 |
| list compiled from Wikidata and court-system sources | 20,728 |
| official or reference list | 15,278 |
| statute: one court per municipality (GeoNames municipalities) | 7,690 |
| search of official pages: courts named | 1,411 |
| reference list: Free Law Project courts-db (BSD-2-Clause) | 791 |
| search of official pages: named list checked against the official count | 759 |
| case-law collection (decisions on record) | 710 |
| official count, one court per county, district, state or province (GeoNames seats) | 624 |
| official directory (CC-BY-4.0), via justicedao ipfs_world_courts | 503 |
| statute: 28 U.S.C. chapter 5, places of holding court | 356 |
| reference list: Tribal Law and Policy Institute, Tribal Court Clearinghouse (tribal-institute.org) | 323 |
| statute: Decreto-Lei 49/2014 maps (juízos and seats), as republished by Decreto-Lei 38/2019 and Decreto-Lei 174/2019 | 207 |
| official directory: EU e-Justice European Court Database | 199 |
| official directory: NSW Local Court court locations, Department of Communities and Justice (CC BY 4.0) | 163 |
| official directory: Annuaire de l'administration, Service-Public.gouv.fr / DILA (Licence Ouverte 2.0) | 115 |
| official directory: Queensland Government courthouse and QGAP locations (CC BY 4.0) | 68 |
| official directory: Courts Service of Ireland, Active Courthouses open data (CC BY 4.0) | 57 |
| official dataset: Court Locations (Victoria), DataVic (CC BY) | 52 |
| official dataset: Geoscience Australia Judicial Courts (CC BY 4.0) | 28 |
| official directory (see source terms), via justicedao ipfs_world_courts | 27 |
| official directory: GOV.UK Find a Court or Tribunal (HMCTS) | 25 |
| official directory: DataBC Court Locations (Open Government Licence - British Columbia) | 17 |
| BIA Courts of Indian Offenses list; reference list: Tribal Law and Policy Institute, Tribal Court Clearinghouse (tribal-institute.org) | 17 |
| OpenStreetMap courthouse | 16 |
| official directory: New Zealand Ministry of Justice court finder (CC BY 4.0) | 16 |
| official directory (etalab-2.0 (Licence Ouverte 2.0 / Open Licence 2.0)), via justicedao ipfs_world_courts | 14 |
| official (Council of Europe, list of participating administrative tribunals) | 11 |
| official directory (ES-datos.gob.es-reutilizacion (condiciones generales; attribution required)), via justicedao ipfs_world_courts | 11 |
| official dataset: NSW Spatial Services Justice Facilities, court houses (Creative Commons) | 4 |
| official (CNMI Judiciary) | 4 |
| official (Washington Courts, tribal court directory) | 4 |
| official (American Samoa Code Title 3, via PacLII) | 2 |
| official (BIOT Administration, Courts Ordinance 1983) | 2 |
| official (Staatsblad 2010, 335) | 2 |
| official directory (Art. 4 Polish Copyright Act (official material)), via justicedao ipfs_world_courts | 2 |
| official (UK legislation: Turks and Caicos Islands Constitution Order 2006, Part VI; Attorney General's Chambers speeches) | 2 |
| official tourism site of the territory (government-run); structure confirmed by the AG's Chambers pages | 2 |
| official (US Department of Justice country page; American Samoa Code Title 3) | 1 |
| official (Staatsblad 2010, 335: Rijkswet Gemeenschappelijk Hof van Justitie) | 1 |
| official (BIOT Administration, Courts Ordinance 1983); BAILII judgments headed London | 1 |
| official (BIOT Administration, Courts Ordinance 1983 and rules) | 1 |
| official directory (facts-only (court name and postal address) from the official Justizportal des Bundes und der Länder court directory, archived copy), via justicedao ipfs_world_courts | 1 |
| official (Court of Justice of the EU) | 1 |
| official directory (Irish PSI Licence (CC BY 4.0-compatible); © Courts Service), via justicedao ipfs_world_courts | 1 |
| official (Niue Government Gazette 04/2026; Niue Act 1966 on PacLII) | 1 |
| PacLII (Pacific legal information institute) court page | 1 |
| official (US District Court for the NMI) | 1 |
| official (St Helena Government, Courts (Appeals and Rules) Ordinance) | 1 |
| official (St Helena Government ordinances; one of four courts of the territory) | 1 |
| official (St Helena Government, Magistrates' Court (Ascension) Ordinance) | 1 |
| official (St Helena Government, Magistrates' Court Ordinance) | 1 |
| official (St Helena Government, Magistrates' Court (Tristan da Cunha) Ordinance 2019) | 1 |
| official (St Helena Government, Courts (Appeals and Rules) Ordinance; 2009 Constitution Order Part 6) | 1 |
| official (Morocco news agency MAP, opening of judicial year 2025; Ministry of Justice carte judiciaire) | 1 |
| official (Morocco news agency MAP; Ministry of Justice decree creating the court) | 1 |

- **Official or reference lists**: each country's judiciary or ministry list of courts, the law that sets the courts and their seats, the Council of Europe's CEPEJ data, the Federal Judicial Center's Judiciaries Worldwide; `source_url` names the list.
- **Wikidata and court-system sources**: courts with a Wikidata item and the court-system structure of each country.
- **Case-law collections**: courts whose decisions Lexifina publishes.
- **Court sweep** (Stages 1-3): courts compiled without a source page, country by country, region by region and district by district, kept only if a second pass or local checks confirmed them: the seat is a real town of that country (GeoNames) and the court is not listed already under another name, language or tier.
- **Search of official pages** (Stages 4-5): the official count of each kind of court, and named lists of courts, from the judiciary's own pages and the laws that set the courts.
- **Official directories** (Stage 6): places where courts sit, and addresses, from the EU e-Justice European Court Database (the 15 member states whose terms allow reuse), GOV.UK Find a Court or Tribunal (OGL), Ireland's Courts Service (CC BY), France's Annuaire de l'administration (Licence Ouverte), Australian federal and state datasets (CC BY), DataBC and Ontario (open government licences), New Zealand's Ministry of Justice (CC BY) and HIFLD courthouses (public domain); US federal district courts and their places of holding court from 28 U.S.C. ch. 5; Portugal's local courts from Decreto-Lei 49/2014. US tribal courts: the Tribal Court Clearinghouse list and the BIA's Courts of Indian Offenses.
- **Outside lists** (Stage 7): the Free Law Project's courts-db (BSD-2-Clause; US courts with their years), the Ministry of Justice's court locations (OGL) and justicedao's ipfs_world_courts (each row under its official source's licence: Argentina's datos.jus.gob.ar, CC BY 4.0; Spain's datos.gob.es; France's Etalab Licence Ouverte; Poland's official materials). Machines matched them to our rows; the rest were judged one by one (same, a seat, a part of a court, missing, closed), and every addition passed the duplicate checks. A named court takes the place of a generic row of its kind at its town.
- **Seat table** (Stage 5): for each kind of court, the towns it sits in and how many sit in each, compiled without a source page, added only up to the official count and only where the list held fewer at that town. **Not from an official list**: check a row before relying on it.
- **Official count, one per county, district, state or province**: where a kind's official count equals the number of a country's counties or provinces, one court at each one's seat (GeoNames).
- **Statute**: Spain's justices of the peace (Ley Orgánica del Poder Judicial, art. 99.1: a Juzgado de Paz in each municipality without a court of first instance), from GeoNames' municipalities.
- Seats and coordinates: [GeoNames](https://www.geonames.org/) (CC BY 4.0) and Wikidata (CC0); 16 rows from OpenStreetMap (ODbL).

Years: where a court's own founding year is unknown, `from` is the year its kind of court was established in that country.

## Coverage

Each country's official number of each kind of court in 2026 ([`data/kinds.csv`](data/kinds.csv), with the page each count came from), found on the judiciary's pages and the laws that set the courts, and counted as that country's law counts them: Turkey's and Colombia's numbered courts count one each; India's and Pakistan's subordinate courts are counted by judge post (23,820 and 2,650) and left out of the totals; Brazil's electoral zones are not courts. A kind's listed courts are the rows that fit it, without copies, plus the seats added for it, up to its count.

| | Official count | Listed | |
|---|---|---|---|
| Courts with professional judges | 103,476 | 102,558 | 99.1 % |
| Lay and community courts (without Uganda's village council courts) | 36,756 | 32,156 | 87.5 % |

Listed is capped at each kind's count. The rows themselves count 10,229 more courts with professional judges than the official totals (5,246 in the United States, 1,075 in Brazil): a row beyond its kind's count stays unless it is shown to be a copy, and India's and Pakistan's subordinate courts, counted by judge post, are outside the totals.

| Countries, by courts with professional judges listed | |
|---|---|
| 99.5 % or more | 151 |
| 90-99.5 % | 36 |
| 50-90 % | 27 |
| below 50 % | 1 |

Largest gaps (courts with professional judges):

| Country | Listed | Official count | Covered |
|---|---|---|---|
| Russia | 10,091 | 10,265 | 98.3 % |
| Mexico | 4,107 | 4,234 | 97.0 % |
| Uganda | 405 | 505 | 80.2 % |
| Turkey | 10,552 | 10,630 | 99.3 % |
| Argentina | 4,576 | 4,613 | 99.2 % |
| Haiti | 196 | 212 | 92.5 % |
| Belgium | 239 | 254 | 94.1 % |
| Guyana | 17 | 29 | 58.6 % |
| Mauritania | 72 | 84 | 85.7 % |
| Cameroon | 175 | 184 | 95.1 % |
| Nigeria | 1,892 | 1,901 | 99.5 % |
| South Africa | 828 | 836 | 99.0 % |
| Aland Islands | 2 | 8 | 25.0 % |
| Benin | 38 | 43 | 88.4 % |
| New Zealand | 9 | 12 | 75.0 % |

## Taxonomy

Each court has a `level` (where it sits in its court system) and a `jurisdiction` (what it hears), beside `judges` and the old `tier`. The levels follow the Council of Europe's CEPEJ categories (supreme courts, courts of appeal, first-instance courts) and split first instance into courts of full and of limited jurisdiction. Constitutional review, administrative justice and the other specialised subjects are values of `jurisdiction`: a constitutional court is `highest` and `constitutional and human rights`, a labour court of appeal `appeal` and `labour and social`. CEPEJ's first-instance courts of general jurisdiction are `first instance` and `general`, `civil` or `criminal`; its specialised first-instance courts are `first instance` with any other subject.

| `level` | |
|---|---|
| `highest` | top court of a country: supreme courts, courts of cassation, constitutional courts and councils, and the top administrative, labour, tax or military court where a country has one |
| `highest, state or province` | top court of a state, province, canton, emirate or other part of a federal country (US state supreme courts, German state constitutional courts, Brazilian state courts of justice) |
| `appeal` | courts that hear appeals from first-instance courts (courts of appeal, high courts of second instance, appellate tribunals) |
| `first instance` | first-instance courts with full jurisdiction in their field: the ordinary district, regional, county or circuit court and the specialised courts at that level |
| `lower` | first-instance courts for minor cases, below the ordinary first-instance court: justices of the peace, magistrates', municipal, police and small-claims courts, and village, customary and other community courts |
| `international` | courts of international organisations and treaties, and hybrid international courts |

| `jurisdiction` | |
|---|---|
| `general` | civil and criminal cases (ordinary courts) |
| `civil` | civil cases only (including civil and commercial courts, small claims, tenancy and enforcement) |
| `criminal` | criminal cases only (including misdemeanour, traffic, investigating, guarantee and sentence-enforcement judges) |
| `constitutional and human rights` | constitutional review; international human-rights courts |
| `administrative` | cases against the state (including courts of accounts, asylum and staff tribunals) |
| `tax` | tax, customs and other fiscal cases |
| `labour and social` | employment, industrial relations, social security and workers' compensation |
| `commercial` | commercial, economic and business cases, insolvency, intellectual property, competition and maritime cases |
| `family and juvenile` | family, children, juvenile offenders, probate and guardianship |
| `military` | military courts and courts-martial |
| `religious` | courts applying religious law (sharia, rabbinical and church courts) |
| `customary and community` | courts applying customary law or run by a community: chiefs', traditional, village, local council and other community courts |
| `electoral` | elections |
| `several specialised` | a kind that groups courts of several specialised subjects, where the row does not say which |
| `other` | other specialised subjects: land, environment, water, agrarian, judicial discipline and similar |
| `unclassified` | nothing in the kind, type or name says what the court hears |

**What it changes.** The old tiers put 96.9 % of courts in one bucket.

| | Categories | Largest | Its share of courts | Effective number of categories |
|---|---|---|---|---|
| `tier` (before) | 3 | trial | 96.9 % | 1.07 |
| `level` | 6 | lower | 50.1 % | 2.13 |
| `jurisdiction` | 16 | general | 65.8 % | 2.22 |
| `level` and `jurisdiction` | 63 in use | lower, general | 38.5 % | 4.43 |

The effective number is 1 / (sum of the categories' squared shares): the number of equal categories that would spread the courts as evenly.

What the 142,973 courts of the old `trial` tier are:

| `level` | `jurisdiction` | Courts | Share |
|---|---|---|---|
| lower | general | 56,888 | 39.8 % |
| first instance | general | 37,137 | 26.0 % |
| lower | customary and community | 11,312 | 7.9 % |
| first instance | criminal | 8,713 | 6.1 % |
| first instance | family and juvenile | 5,021 | 3.5 % |
| first instance | civil | 4,396 | 3.1 % |
| first instance | several specialised | 3,983 | 2.8 % |
| first instance | labour and social | 3,839 | 2.7 % |
| lower | civil | 2,879 | 2.0 % |
| lower | criminal | 2,635 | 1.8 % |
| first instance | administrative | 1,744 | 1.2 % |
| first instance | religious | 1,513 | 1.1 % |
| | 9 other combinations | 2,913 | 2.0 % |

By continent the old tier is 96.0-97.5 % `trial` everywhere; the new axes differ widely:

| Continent | Courts | Trial (old) | Lower | First instance: general | civil or criminal only | specialised | Customary and community | Lay or community judges |
|---|---|---|---|---|---|---|---|---|
| Africa | 19,727 | 96.8 % | 70.5 % | 17.2 % | 0.6 % | 8.5 % | 41.0 % | 38.3 % |
| Asia | 31,339 | 97.3 % | 20.1 % | 33.8 % | 24.9 % | 18.4 % | 3.5 % | 3.7 % |
| Europe | 26,821 | 96.7 % | 58.3 % | 29.7 % | 0.7 % | 7.9 % | 0.0 % | 29.3 % |
| North America | 30,316 | 96.0 % | 57.6 % | 29.6 % | 2.4 % | 6.4 % | 1.5 % | 4.7 % |
| South America | 37,232 | 97.5 % | 50.3 % | 16.3 % | 11.4 % | 19.4 % | 0.0 % | 32.5 % |
| Oceania | 2,142 | 96.8 % | 88.3 % | 5.1 % | 0.1 % | 3.2 % | 81.5 % | 79.6 % |

The 12 countries with the most courts are 82.7-99.6 % `trial`; their share of lower courts runs from 0.0 % (Brazil, China) to 93.4 % (Spain):

| Country | Courts | Trial (old) | Lower | First instance: general | civil or criminal only | specialised |
|---|---|---|---|---|---|---|
| United States | 21,178 | 98.9 % | 63.7 % | 27.9 % | 1.2 % | 6.2 % |
| Turkey | 10,554 | 99.6 % | 19.2 % | 0.0 % | 58.7 % | 21.7 % |
| Russia | 9,657 | 98.6 % | 70.1 % | 26.2 % | 0.0 % | 2.3 % |
| Peru | 9,181 | 99.5 % | 73.4 % | 1.0 % | 1.1 % | 24.0 % |
| Spain | 8,233 | 99.1 % | 93.4 % | 5.4 % | 0.0 % | 0.3 % |
| Venezuela | 7,021 | 96.2 % | 74.7 % | 0.3 % | 12.2 % | 9.0 % |
| Colombia | 6,058 | 98.9 % | 51.4 % | 6.2 % | 17.8 % | 23.5 % |
| Brazil | 5,658 | 98.3 % | 0.0 % | 69.9 % | 0.0 % | 28.4 % |
| Argentina | 5,073 | 94.6 % | 38.1 % | 9.5 % | 28.4 % | 18.5 % |
| Mexico | 4,229 | 82.7 % | 21.8 % | 49.5 % | 4.0 % | 7.5 % |
| China | 4,045 | 98.9 % | 0.0 % | 95.7 % | 0.0 % | 3.2 % |
| Nigeria | 3,692 | 98.5 % | 77.6 % | 2.2 % | 0.4 % | 18.3 % |

Against the official counts ([`data/kinds.csv`](data/kinds.csv); kinds counted court by court, Uganda's village council courts left out as above), by level:

| Level | Kinds | Official count | Listed | Covered |
|---|---|---|---|---|
| Highest courts of a country | 474 | 487 | 447 | 91.8 % |
| Highest courts of a state or province | 127 | 196 | 196 | 100.0 % |
| Appeal courts | 657 | 4,298 | 4,128 | 96.0 % |
| First-instance courts | 1,473 | 61,104 | 60,865 | 99.6 % |
| Lower courts | 390 | 74,147 | 69,078 | 93.2 % |

By jurisdiction, coverage runs from 70.5 % (`customary and community`) to 99.9 % (`religious`) among subjects with 100 or more official courts.

**How rows are classified.** Each kind of court (2,721 names by country) is classified by keyword rules on its English and native names (for example *justice of the peace*, *juzgado de paz*, *magistrates'*, *municipal*, *summary* for lower courts; *sharia*, *kadhi*, *rabbinical* for religious courts; *labour*, *trabajo*, *Arbeit*, *social* for labour and social courts); 53 kinds the rules get wrong are set by hand (municipal courts that are the ordinary first-instance courts in Croatia, Bosnia, Czechia and Slovakia; local courts that are customary courts in Sierra Leone, Zambia and the Solomon Islands). A row takes its kind's level and jurisdiction; rows of the 75 kinds that group several subjects take the subject from their own name; rows without a kind are classified by the same rules on their `type` and name, without the seat's name. `level` only refines `tier`.

| Classified from | Courts | |
|---|---|---|
| kind | 114,713 | 77.7 % |
| kind, set by hand | 5,511 | 3.7 % |
| kind, by the row's name | 8,823 | 6.0 % |
| type and name | 18,576 | 12.6 % |
| unclassified | 0 | 0.0 % |

**Spot check.** 100 kinds drawn at random (seed 1130), each read against the country's court system before any rule was changed for them: 90 had both level and jurisdiction right (99 the level, 90 the jurisdiction), 98.3 % of their 10,155 courts. An earlier sample of 120 kinds (seed 20261129), used to correct the rules, had 104 right. 25 of the 26 errors found are corrected in this build.

## Accuracy

The rows added in Stage 5 were spot-checked against official pages: 20 added seats at random in each of the 50 countries with the most added (1,000 seats). Of the 353 a quick search settled, 342 (96.9 %) hold a court of that kind; 200 of the unsettled were searched again, and 116 of the 138 then settled (84.1 %) do. If the seats still unsettled are like the rest, about 89 % of the added seats are right. Where the court exists, the number of such courts at the town agreed, or was within one, 91.5 % of the time. Two kinds whose seats the checks mostly rejected have no added rows (Uganda's Grade II magistrates' courts, which are being phased out, and Mexico's federal collegiate appeal courts).

Older rows: Stage 4's web check of 9,574 rows found 23 % failing, mostly over what a row is, not whether the court exists. Stage 5 gives every row a `row_type`, makes plural names singular, takes seats from the court's name, ends courts closed by reforms (Sweden's city courts in 1971, Italy's 2013 judicial map, France's 2020 merger into tribunaux judiciaires), and removes copies: a second row for a court already listed at its town, where the town holds more rows than the seat table has courts and the rows share their distinguishing words. About 26 of 30 removals in a sample were copies, so [`data/removed.csv`](data/removed.csv) also holds a few real courts.

Stage 6 compares every pair of rows at one place: same country, tier and numbers in the name, the same kind of court (round 5's kinds, or a dictionary of court words in about 15 languages), and names that agree once kind and place words are set aside, Cyrillic and Greek transliterated. A hand check of each rule found 95 % or more of its pairs to be copies; spelling-only matches (two different districts, Bagram and Bagrami) are left in. Every row added since is checked against the list before it goes in. The same check found real courts Stage 5 had removed (58 US federal district courts taken for copies of their bankruptcy courts, 15 French tribunaux judiciaires): they are back.

## Stages

1. **First list** (29 Nov 2026). The courts of the world law map: highest and appeal courts of every country, first-instance courts from national court lists, Wikidata and court-system sources, international courts, and a first court sweep (12,393 courts).
2. **Second sweep** (29 Nov 2026). The gaps left after the first sweep, region by region and kind by kind: 14,788 more courts (court sweep, local checks), among them US county and municipal courts, Russia's city district courts, garrison military courts and justices of the peace (one entry per town), Turkey's and Iran's first-instance courts, and Mexico's state courts.
3. **Every district checked** (29 Nov 2026). Each kind of first-instance court checked against every district, county and municipality (GeoNames districts where a country has 50 or more, else towns of 5,000 or more: 51,379 units in 162 countries): 20,437 more courts (court sweep). Ids made unique: 39 ids had been shared by 163 rows; a shared id now ends in a short hash, and every other id is unchanged.
4. **Official counts** (29 Nov 2026). Country by country: the official number of each kind of court, from the judiciary's own pages and the laws that set the courts, then the courts still missing named from those pages: 1,472 more courts. Samples of 20 rows per country checked against the web: 23 % of 9,574 checked rows failed, mostly over what a row is (a seat of one court, a court that has closed, a numbered placeholder, a grouping of case law); Stage 5 corrects them.
5. **Every country against its official count** (29 Nov 2026). Each country's courts held kind by kind against the official counts (3,155 kinds of court, among them each US, Argentine, Australian, Canadian and Nigerian state's or province's own), counted as its law counts them. Corrected: 1,873 plural names made singular, 1,221 seats taken from the court's name, 154 courts ended by reforms, and every row given a `row_type` (9,004 numbered, 2,670 seats of a court, 233 courthouses). Removed ([`data/removed.csv`](data/removed.csv)): 2,966 copies of a court already listed at its town, 79 groupings of case law, 70 rows no kind of court fits. Added: 31,298 rows standing for 71,477 courts: each kind's missing seats from seat tables (62,304 courts), named lists found on official pages (847, mostly Tanzania's primary courts), one court per county or province where the count says so (636), and Spain's 7,690 justices of the peace from the statute. Listed now: 99.3 % of the 103,734 courts with professional judges; the added seats are about 89 % right by a web check of 1,000.
6. **No copies, every court at its place** (30 Nov 2026). A matcher compares every pair of rows at one place across about 15 languages (Cyrillic and Greek transliterated) and removes 1,584 copies; a hand check found 95 % or more of each rule's pairs to be copies, and every row added since is checked against the list first. It also brought back 77 real courts Stage 5 had taken for copies (58 US federal district courts, 15 French tribunaux judiciaires). Australia, Canada and Nigeria lose 23 nationwide kinds that counted their state courts a second time, and foreign courts (the Privy Council, the Caribbean Court of Justice, Danish courts) leave the counts of the countries that appeal to them. Added: 385 courts no list had (344 US tribal courts; Turks and Caicos, Saint Helena, Niue, the British Indian Ocean Territory, American Samoa and the Northern Mariana Islands; the courts of first instance of Aruba, Curaçao and Sint Maarten; the EU General Court and 11 international administrative tribunals), and from official directories 1,283 places where a court also sits, 24 missing courts and 4,296 addresses. 33 courts merged by reforms are now seats of the court that absorbed them (Greece 2024, Belgium 2014), and 55 old courts get their end year. Each court sits under the ISO 3166 code of its territory (Crimea and the occupied parts of Ukraine under UA). New columns: level and jurisdiction (see Taxonomy), address and postcode.
7. **Three more lists checked** (30 Nov 2026). The Free Law Project's courts-db, the Ministry of Justice's court locations and justicedao's ipfs_world_courts held against the list: machines matched 876 courts by name, the other 3,995 were judged one by one against our rows, and every addition passed the duplicate checks. Added: 969 courts sitting in 2026 (503 Argentine federal and national courts, 409 US courts, among them tribal appellate courts and town and village justice courts, and courts in the UK, France, Spain, Poland and Ireland) and 378 US courts that have closed, each with its years; 296 generic rows gave way to the named courts, and 457 courts of group rows are now named rows. 470 US courts get their own founding year and 32 courts their end year from courts-db; 136 get an official address.

## Licence

Data: [CC BY 4.0](LICENSE). Attribution: Lexifina; GeoNames (CC BY 4.0); Wikidata (CC0); OpenStreetMap contributors (ODbL) for the rows marked OpenStreetMap; Free Law Project courts-db (BSD-2-Clause, © Free Law Project) for US court years; contains public sector information licensed under the Open Government Licence v3.0 (UK court locations, GOV.UK Find a Court or Tribunal); datos.jus.gob.ar (CC BY 4.0), datos.gob.es, Etalab (Licence Ouverte 2.0) and the other official directories named in `source_url` and `address_source`.

Corrections are welcome: open an issue or a pull request with the court, its seat and a source.
