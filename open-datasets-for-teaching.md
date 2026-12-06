# Open datasets for hands-on data analysis teaching

Curated sources for undergrad practice (EDA, SQL, visualization, statistics, storytelling). Prefer datasets that are **documented**, **redistributable for teaching**, and **sized for laptops** unless the goal is scale.

Always check the license / terms before redistributing copies in a course repo. Prefer CC / open-government / public-domain where possible.

---

## How to choose for a course

| Goal | Prefer | Avoid as first assignment |
| ---- | ------ | ------------------------- |
| First EDA / DSC 10-style | Clean CSV, data dictionary, 1k–100k rows | Scraped dumps with no codebook |
| SQL / DSC 100 | Multi-table relational sample DBs | Single flat CSV |
| Cleaning / DSC 80 | Real missingness, mixed types, joins across files | Perfectly tidy toy data |
| Stats / DSC 152 | Clear question + measurable outcomes | Pure text/image corpora |
| Capstone / DSC 180 | Domain story + stakeholder question | Overused Kaggle competitions only |
| Local engagement (UCSD) | San Diego / California open data | Only synthetic global toys |

**Suggested assignment pattern:** give a question → require cleaning notes → 2–3 analyses → one chart that answers the question → short written conclusion for a non-technical reader.

---

## 1. Relational / SQL practice (multi-table)

| Dataset | What it is | Why teach with it | Link |
| ------- | ---------- | ----------------- | ---- |
| **Chinook** | Digital music store (artists, albums, invoices, customers) | Best all-round starter; multi-table joins; small enough to inspect by eye | [Chinook DB](https://github.com/lerocha/chinook-database) |
| **Sakila / Pagila** | DVD rental (films, actors, rentals, payments) | Classic many-to-many; date arithmetic; Pagila = Postgres port | [Sakila](https://dev.mysql.com/doc/sakila/en/) · [Pagila](https://github.com/devrimgunduz/pagila) |
| **Northwind** | Classic order / product / employee schema | Ubiquitous in tutorials; good for GROUP BY / revenue questions | Widely mirrored (e.g. Microsoft sample DBs) |
| **AdventureWorks** | Large bike manufacturer (~70 tables) | Navigate unfamiliar schemas; closer to real BI warehouses | [Microsoft samples](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure) |
| **MySQL Employees** | Synthetic HR (~4M rows) | Scale: indexes, slow queries, aggregation cost | [MySQL employees DB](https://dev.mysql.com/doc/employee/en/) |

---

## 2. Clean-ish tabular data for EDA, viz, and storytelling

| Dataset / portal | Domain | Teaching angle | Link |
| ---------------- | ------ | -------------- | ---- |
| **Our World in Data** | Health, climate, energy, demography | Entity–year panels; trends; window-function practice; excellent docs | [ourworldindata.org/data](https://ourworldindata.org/data) |
| **FiveThirtyEight data** | Politics, sports, culture | Clean CSVs + article context → model for “data journalism” writeups | [github.com/fivethirtyeight/data](https://github.com/fivethirtyeight/data) |
| **World Bank Open Data** | Development indicators | Sparse panels, missingness, country comparisons | [data.worldbank.org](https://data.worldbank.org/) |
| **FRED (St. Louis Fed)** | Macro / economic time series | Joining series, recession periods, growth rates | [fred.stlouisfed.org](https://fred.stlouisfed.org/) |
| **Gapminder** | Global development classics | Teaching correlation ≠ causation; animated-trend storytelling | [gapminder.org/data](https://www.gapminder.org/data/) |
| **CDC WONDER / NCHS** | Public health | Rates vs counts, age adjustment caveats | [wonder.cdc.gov](https://wonder.cdc.gov/) |
| **NOAA / NCEI climate** | Weather & climate | Time series, seasonality, outliers | [ncei.noaa.gov](https://www.ncei.noaa.gov/) |
| **NASA Earthdata** | Earth science | Scientific metadata; filter for CSV-friendly products | [earthdata.nasa.gov](https://www.earthdata.nasa.gov/) |
| **Tableau sample data** | Mixed business / social | Dashboard-friendly; works outside Tableau too | [Tableau sample data](https://public.tableau.com/en-us/s/resources) |

---

## 3. Messy / realistic “analyst job” practice

### NYC TLC trip records
[TLC trip data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) — Monthly Parquet files of every yellow/green taxi and for-hire trip in New York City. **Size:** one yellow-taxi month is typically ~3 million rows and ~50–65 MB compressed (~40M+ rows / ~700 MB for a full year of yellow alone); green and FHV files add more. **Fields (~19 for yellow):** pickup/dropoff timestamps, passenger count, trip distance, rate code, store-and-forward flag, pickup/dropoff taxi-zone IDs, payment type, and itemized money columns (fare, tip, tolls, surcharges, airport fee, total). Join to the separate taxi-zone lookup for neighborhood names. Expect dirty rows (zero distance, negative fares, impossible durations). **Questions:** How do fares, tips, and trip lengths vary by hour, weekday, and zone? Which airport and borough flows dominate revenue? What share of trips look like data-quality failures? How did congestion surcharge / CBD fees change rider behavior?

### Chicago Data Portal (flagship tables)
[data.cityofchicago.org](https://data.cityofchicago.org/) — Living municipal extracts; two workhorse tables for courses are **311 Service Requests** (~14M rows, ~39 columns: request number/type/code, creating and owning departments, status, origin channel, created/modified/closed timestamps, street address / ZIP, and geography fields) and **Crimes 2001–Present** (~8.7M rows, ~22 columns: case ID, date, block, IUCR codes, primary type/description, location description, arrest/domestic flags, beat/district/ward/community area, FBI code, coordinates). Downloads are large CSVs updated continuously; assign a filtered year or community area for laptop work. **Questions:** Which 311 request types take longest to close, and how does that vary by ZIP or department? Are crime counts shifting by type and community area over years (with caveats about reporting)? Can students join 311 + crime + ward boundaries to tell a neighborhood operations story?

### data.gov
[data.gov](https://www.data.gov/) — Not one table but a **catalog of ~500k–560k+ datasets** from federal, state, local, and tribal publishers, with mixed formats (CSV, JSON, XML, geospatial services, PDFs, APIs). Individual downloads range from tiny spreadsheets to multi-GB archives; metadata quality and link rot vary widely. **“Fields”** at the catalog level are title, agency, description, keywords, license, update frequency, and resource URLs/formats—students must then open a chosen payload whose schema is unique to that dataset. **Questions (meta-analytic / discovery skills):** Given a policy question (e.g., air quality, student aid, wildfire), which datasets are usable? How complete is the metadata? What cleaning and joins are needed after download? This trains the real analyst skill of *finding and vetting* data, not just analyzing a handed CSV.

### OpenStreetMap extracts (e.g., Geofabrik)
[Geofabrik downloads](https://download.geofabrik.de/) / [OpenStreetMap](https://www.openstreetmap.org/) — Crowd-mapped geographic features as nodes, ways, and relations with free-form key–value **tags** (e.g., `highway=residential`, `amenity=cafe`, `name=*`). **Size:** California’s latest `.osm.pbf` is about **1.2 GB** (~185M objects / tens of millions of tags in regional taginfo stats); city extracts or pre-built shapefile/GeoPackage layers are much smaller for class use. There is no fixed “column list”—after import (or using prepared layers for roads, buildings, POIs), students work with geometry plus tag columns they pivot into features. **Questions:** How dense are parks, bike lanes, or grocery stores across San Diego neighborhoods? How does the road network connectivity differ by community? What fraction of amenities lack names or opening hours (data-quality audit)? Pair with census tracts for access-equity analysis (DSC 170 flavor).

### Stack Overflow Developer Survey
[survey.stackoverflow.co](https://survey.stackoverflow.co/) — Annual opt-in microdata on developers worldwide. **Size:** on the order of **~50k–65k respondents** and **~100+ columns** in the public CSV (2024 public file ~65k rows / 114 columns / ~160 MB; 2025 published results used ~49k qualifying responses), plus a schema/codebook file. **Fields** span demographics (age, education, country), work (employment, remote, org size, years coding, developer type), compensation (`CompTotal` + currency), tech stacks (multi-select languages/tools—often semicolon-delimited and messy), AI-tool attitudes, and community participation. Heavy missingness and multi-select encoding are the pedagogical “mess.” **Questions:** How does compensation vary by country, experience, education, and remote status (after currency conversion)? Which languages correlate with higher pay or AI-tool use? How biased is an opt-in SO sample relative to the broader workforce?

### Kickstarter / crowdfunding dumps (Web Robots)
[webrobots.io/kickstarter-datasets](https://webrobots.io/kickstarter-datasets/) — Monthly scrapes of Kickstarter projects as many CSV/JSON shards (often **dozens of files per month**, thousands of rows each; merged historical builds on the order of **~200k unique projects**). **Fields** include project id/name/blurb, category (often JSON-encoded), country/currency, Unix timestamps for created/launched/deadline, goal and pledged amounts (plus USD conversion fields of uneven quality), backers count, and `state` (successful / failed / canceled / live / suspended), plus nested creator/location/url blobs. Cleaning means parsing JSON cells, converting timestamps, deduplicating across scrapes, and harmonizing currencies. **Questions:** What predicts campaign success—category, goal size, campaign length, country, staff pick? How has success rate changed over time? Are “almost funded” projects systematically different from clear failures?

---

## 4. Statistics & experimental design (classroom-safe)

| Resource | Notes | Link |
| -------- | ----- | ---- |
| **jamovi teaching datasets** | 12 synthetic CSVs + dictionaries + verified results; CC BY 4.0; t-tests, ANOVA, regression, chi-square | [nicholaskarlson.github.io/data](https://nicholaskarlson.github.io/data/) |
| **UCI Machine Learning Repository** | Classic small supervised sets (wine, iris, adult income, etc.); good for regression/classification demos after stats | [archive.ics.uci.edu](https://archive.ics.uci.edu/) |
| **OpenIntro datasets** | Tied to open stats textbooks; clean teaching examples | [openintro.org/data](https://www.openintro.org/data/) |
| **R datasets / `seaborn` / `plotly` sample sets** | Tiny built-ins (tips, penguins, diamonds) for live demos | Bundled with packages |

Use **synthetic / teaching** sets when you need answer keys and no PII. Use **real open data** when you want authenticity and ambiguity.

---

## 5. Local & California (high engagement for UCSD / HDSI)

| Source | Examples of usable themes | Link |
| ------ | ------------------------- | ---- |
| **City of San Diego Open Data** | Budget & CIP, business tax certificates, Fire/EMS calls, police beats, parks, parking, leases | [data.sandiego.gov](https://data.sandiego.gov/) |
| **SANDAG / SD GIS open data** | Regional planning, demographics, transportation GIS | [sdgis-sandag.opendata.arcgis.com](https://sdgis-sandag.opendata.arcgis.com/) |
| **County of San Diego open data** | Public health, elections, services (browse ArcGIS hubs) | Search “San Diego County open data” |
| **California Open Data Portal** | Statewide agency CSVs | [data.ca.gov](https://data.ca.gov/) |
| **Caltrans Performance Measurement System (PeMS)** | Traffic volumes / congestion (heavier) | [dot.ca.gov / PeMS](https://dot.ca.gov/programs/traffic-operations/mpr/pems-source) |
| **CA Energy / Air Resources** | Energy use, emissions inventories | State open-data catalogs |

**Example San Diego assignment seeds**

- Business tax certificates: industry mix by ZIP / council district over time  
- Fire/EMS calls: seasonality, response by problem type, geographic hotspots  
- Operating + CIP budget: department spending vs adopted budget (variance analysis)  
- Parks + demographics: access equity (join city parks to census tracts)

---

## 6. Portals & “find your own data” catalogs

Good for teaching **data discovery** (a real analyst skill):

| Portal | Strength |
| ------ | -------- |
| [data.gov](https://www.data.gov/) | US government breadth |
| [data.sandiego.gov](https://data.sandiego.gov/) | Local civic projects |
| [data.ca.gov](https://data.ca.gov/) | California agencies |
| [Google Dataset Search](https://datasetsearch.research.google.com/) | Cross-repository discovery |
| [AWS Open Data Registry](https://registry.opendata.aws/) | Large cloud-hosted sets |
| [Harvard Dataverse](https://dataverse.harvard.edu/) | Academic deposits |
| [Zenodo](https://zenodo.org/) | Open research deposits |
| [Kaggle Datasets](https://www.kaggle.com/datasets) | Volume + community notebooks (mixed quality/licenses) |
| [OpenML](https://www.openml.org/) | ML benchmarking sets |

---

## 7. Suggested course pack (minimal set that covers analyst skills)

A compact kit that maps to HDSI-style skills without depending on one vendor:

1. **Chinook** — SQL joins & revenue questions (DSC 100)  
2. **A FiveThirtyEight or OWID CSV** — EDA + storytelling (DSC 10 / 80 / 106)  
3. **One messy municipal extract** (San Diego Fire/EMS or Chicago 311) — cleaning + dashboards (DSC 80)  
4. **MATH 183 / DSC 152 companion** — jamovi set or OpenIntro set for hypothesis tests  
5. **NYC TLC one-month Parquet** (or a filtered San Diego traffic subset) — scale / DuckDB (DSC 102 themes)  
6. **Student-chosen San Diego open dataset** — capstone-style question + presentation (DSC 180)

---

## 8. Pedagogy notes

- **Publish the question before the dataset** so students don’t reverse-engineer a Kaggle leaderboard.  
- Require a **data dictionary** (student-written if missing): column meaning, units, missingness.  
- Ban or limit “auto EDA” reports as the final deliverable; require a **decision-relevant conclusion**.  
- For group work, assign **roles**: wrangler, analyst, viz, writer—mirrors real analyst teams.  
- Keep a **known-good solution notebook** private for TAs; use synthetic sets when you need exact answer keys.

---

## Related project docs

- [bsc-data-analysis-jobs.md](./bsc-data-analysis-jobs.md) — job skills these projects should exercise  
- [hdsi-curriculum-for-data-analysis-jobs.md](./hdsi-curriculum-for-data-analysis-jobs.md) — UCSD HDSI course map  

*Licenses and URLs change; verify terms before packaging data into a course repository.*
