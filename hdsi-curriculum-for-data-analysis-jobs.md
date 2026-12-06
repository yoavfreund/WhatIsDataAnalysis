# HDSI curricula that prepare UCSD graduates for data analysis jobs

A map from **entry-level data analyst / BI / business analytics** skill expectations to the **UC San Diego Halıcıoğlu Data Science Institute (HDSI)** undergraduate programs: Data Science (DSC-BS-001), Business Data Science (DSC-BS-002), and the Data Science minor.

Sources: [UCSD Catalog — Data Science curriculum](https://catalog.ucsd.edu/curric/DSC-ug.html), [DSC course descriptions](https://catalog.ucsd.edu/courses/DSC.html) (2025–27). Requirements can change; always verify with HDSI advising.

---

## Bottom line for HDSI students

The **Data Science B.S. core already covers most of what junior analyst employers screen for**: Python analysis, SQL, statistics, visualization, and a portfolio-ready senior project. Graduates are often *overprepared* on ML/systems relative to typical analyst jobs, and *underprepared* on Excel and corporate BI tools (Tableau / Power BI) unless they add those outside the core.

| Employer expectation | Covered well in HDSI core? | Primary UCSD courses |
| -------------------- | -------------------------- | -------------------- |
| Python for tabular analysis | Yes | DSC 10, DSC 80 |
| SQL / relational databases | Yes | **DSC 100** |
| Statistics / inference | Yes | ECON 120A *or* MATH 183 *or* MATH 181A; **MATH 189 or DSC 152** |
| Visualization & reporting | Partial (web/D3, not Tableau) | **DSC 106**; also DSC 10/80 |
| Spreadsheets (Excel) | Weak in catalog | Self-study / internship |
| Data cleaning / EDA lifecycle | Yes | **DSC 80**; DSC 102 |
| Communication / ethics | Partial | COGS 9; DSC 167; DSC 180A–B |
| Domain context | By design | Subject-domain sequence + electives |
| ML / predictive modeling | Yes (often beyond analyst needs) | DSC 40A–B, 140A–B, 148 |

---

## 1. Data Science major (DSC-BS-001) — analyst-relevant path

112 units. Goal in the catalog: students equally versed in predictive modeling, data analysis, and computation, plus a subject domain and ethics.

### Lower division (build the analyst foundation)

| Course | Title (short) | Why it matters for analyst jobs |
| ------ | ------------- | ------------------------------- |
| **COGS 9** | Intro to Data Science | Conceptual framing of the field |
| **DSC 10** | Principles of Data Science | Python, tabular data, viz, inference, real datasets — closest to day-one analyst work |
| **DSC 20** | Programming & basic data structures | Abstraction, Python depth |
| **DSC 30** | Data structures & algorithms (Java) | Stronger CS background; helps technical interviews more than daily analyst work |
| **DSC 40A** | Theoretical foundations I | Regression/classification, discrete probability, ERM — theory behind “fit a model” |
| **DSC 40B** | Theoretical foundations II | CS theory under data science methods |
| **DSC 80** | Practice & application of data science | **Key course**: full data science lifecycle (cleaning, stats, ML, viz, data systems) |
| MATH 18 / 31AH | Linear algebra | Required quantitative base |
| MATH 20A–C / 31BH | Calculus sequence | Required quantitative base |

**Subject-domain sequence (choose one — pick based on target industry):**

| Sequence | Courses | Good fit for |
| -------- | ------- | ------------ |
| Business Analytics & Econometrics | ECON 1, ECON 3 | Product / marketing / finance / consulting analytics |
| ML & AI | COGS 14A, COGS 14B | More research / DS-leaning roles |
| Science | BILD 1, BILD 3 | Biotech / health / life-science analytics |
| Social Sciences I | POLI/ECON survey + methods options | Policy / civic / survey analytics |
| Social Sciences II | SOCI 60, USP 4 | Urban / sociology / applied social data |

For classic **data analyst / BI** roles, **Business Analytics & Econometrics (ECON 1 + 3)** is usually the most direct domain signal.

### Upper division core (map to job skills)

| Course | Catalog focus | Analyst-job priority |
| ------ | ------------- | -------------------- |
| **DSC 100** | SQL, relational modeling, schema design, DB-backed apps | **Must master** — most common live interview skill |
| **DSC 106** | Viz principles; implement with D3 / web tools | **Must master principles**; add Tableau/Power BI on the side |
| ECON 120A **or** MATH 183 **or** MATH 181A | Probability / statistics | **Must master** |
| **MATH 189 or DSC 152** | Exploratory data analysis & inference (or DSC equivalent) | **Must master** — closest to “analyze this dataset” |
| **DSC 102** | Spark/Hadoop-style systems, scalable prep/cleaning | High value at larger tech/data orgs; optional for many analyst roles |
| DSC 140A *or* CSE 150A | Probabilistic modeling / ML | Differentiator for stronger analyst / early DS roles |
| DSC 140B *or* CSE 151A | Representation learning / deep learning | Often beyond junior analyst needs |
| DSC 148 *or* CSE 158 | Data mining (patterns, classification, clustering) | Useful; interview-friendly applied ML |

### Capstone (portfolio)

| Course | Role |
| ------ | ---- |
| **DSC 180A–B** | Two-quarter project: problem → domain → clean data → model → ethics → system → present. This is the strongest résumé artifact in the major. |

Treat 180A–B like a **public case study**: clear question, messy data, SQL/Python work, visuals, and a business/stakeholder conclusion—not only a model accuracy number.

### Electives that strengthen an analyst profile (20 units)

Prioritize electives that add **domain + applied stats + communication**, not only more deep learning.

**Strong for junior analyst / BI / business analytics**

- **ECON 120B–C** — econometrics (causal-ish thinking, regression in practice)
- **MGT 103, MGT 153** — business/management analytics flavor (on approved list)
- **DSC 167** — fairness & algorithmic decision-making (ethics interview talking points)
- **DSC 104** — beyond relational / NoSQL (if targeting data-platform-adjacent analyst work)
- **DSC 161** / POLI text-as-data options — unstructured text analytics
- **DSC 170** — spatial / GIS analytics (urban, logistics, public sector)
- **COGS 108** — data science in practice (also a minor option path)
- **MATH 181\*** / **MATH 180\*** — deeper probability/stats if aiming quantitative analyst roles

**Useful but secondary for “classic” analyst jobs**

- Extra CSE vision/NLP/ML courses (CSE 151B, 152\*, 156, etc.) — better for DS/ML engineer tracks
- Heavy optimization (DSC 123A–B) — better for OR / modeling roles

**Outside catalog but worth adding (gaps)**

- Excel / Google Sheets fluency (pivot tables, lookups, messy workbook cleanup)
- Tableau Public or Power BI portfolio dashboard (DSC 106 teaches *principles*; industry screens for *BI tools*)
- Internship credit via **DSC 197** when possible

---

## 2. Business Data Science major (DSC-BS-002)

96 units. Explicitly aimed at **data-driven decision-making in business**—often a closer match to “business analyst / analytics” job titles than the pure DSC major.

### Technical spine (lighter than DSC major)

- DSC 10, 20, 40A, 80  
- MATH 18 + 20A–C  
- DSC 31, MGT 45 (domain/accounting foundation)  
- Core: MATH 183, **DSC 100**, **DSC 140A**, DSC 148 *or* MATH 189  
- Capstone: **DSC 181 / MGT 191** (one quarter)

### Business core (what pure DSC majors often lack)

Examples from the catalog core: **MGT 100, 127, 160, 168, 180** — strategy, org, and applied management context that hiring managers in industry recognize.

### Elective pattern

- 2 upper-division DSC courses (100–170 or 190)  
- 2 upper-division MGT courses from the approved list (e.g. marketing, operations, analytics-flavored MGT)

**When to prefer this path:** student wants product analytics, marketing analytics, operations analytics, consulting, or BI roles and wants business literacy on the transcript—not primarily research/ML.

---

## 3. Data Science minor — for non-DSC majors

56 units. Intended for students whose primary major is elsewhere but who want data-analysis competence.

**Lower division:** COGS 9, DSC 10/20/30/80, MATH 18 + 20A–C  

**Upper division:**

- Stats: ECON 120A *or* MATH 183 *or* MATH 181A  
- MATH 189  
- One of: DSC 140A/B, CSE 150A/151A, DSC 148, COGS 118A/B  
- **DSC 106 *or* COGS 108**  
- One additional upper-division DSC (100–196)

**Analyst takeaway:** A strong minor for Econ, Math, CogSci, Biology, Poli Sci, etc., is enough for many junior analyst roles **if** the student also builds SQL (aim for **DSC 100** as the free-choice UD DSC course) and a small project portfolio.

---

## 4. Recommended “analyst-ready” mastery checklist (HDSI edition)

A competitive UCSD/HDSI candidate for junior data analyst / BI roles should be able to show:

1. **DSC 10 + DSC 80 projects** — clean a messy table, EDA, clear charts, written conclusion  
2. **DSC 100** — multi-table SQL (joins, GROUP BY, window functions / CTEs as taught)  
3. **MATH 189 or DSC 152 + intro stats** — explain uncertainty, not only point estimates  
4. **DSC 106 (or COGS 108)** — principled visualization; plus **one** Tableau/Power BI artifact  
5. **Domain signal** — ECON sequence and/or electives matching the industry  
6. **DSC 180A–B or DSC 181** — polished case study on GitHub / personal site  
7. **Excel competence** — even if never a DSC course (practice on real CSVs)  
8. **Optional edge:** DSC 102 (Spark), ECON 120B–C (econometrics), DSC 167 (ethics), internship (DSC 197)

---

## 5. How HDSI compares to a “generic” analyst curriculum

| Typical bootcamp / self-taught stack | HDSI equivalent | Gap / surplus |
| ------------------------------------ | --------------- | ------------- |
| Excel | Informal | **Gap** — add deliberately |
| SQL | DSC 100 | Strong |
| Python/pandas | DSC 10, 80 | Strong |
| Tableau / Power BI | DSC 106 (D3) | **Tool gap**, principles covered |
| Basic stats | MATH/ECON stats + MATH 189 / DSC 152 | Strong |
| A/B testing / causal | Electives (e.g. econometrics); deeper causal mainly graduate (e.g. DSC 245) | Partial at undergrad |
| ML intro | DSC 40A–B, 140\*, 148 | **Surplus** vs many analyst jobs |
| Capstone | DSC 180A–B / 181 | Strong |

HDSI graduates should **translate** their transcript for recruiters: emphasize DSC 80, 100, 106, stats, domain, and capstone as *analysis* work; mention ML courses as upside, not the headline, unless applying to data scientist roles.

---

## 6. Practical advising notes (UCSD-specific)

- **Selective major:** screening typically involves DSC 10, MATH 18/31AH, MATH 20C/31BH (confirm current HDSI selective-major page).  
- **CSE double major / minor rules:** CSE majors generally cannot also major/minor in DSC or Business Data Science—plan early.  
- **San Diego / SoCal market:** biotech, defense/gov contractors, startups, and large tech satellite offices all hire analysts; domain sequence (bio vs econ vs social) should match that target.  
- Catalog and offerings change; use [HDSI course offerings](https://datascience.ucsd.edu/current-students/course-offerings/) and advising for the quarter plan.

---

*Companion overview of job titles and salaries: [bsc-data-analysis-jobs.md](./bsc-data-analysis-jobs.md).*  
*Open datasets for hands-on labs and projects: [open-datasets-for-teaching.md](./open-datasets-for-teaching.md).*
