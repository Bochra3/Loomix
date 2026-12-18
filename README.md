# LOOMIX — Anime Content Opportunities

### Data Visualization & Dashboard Design | Power BI

LOOMIX is a fictional streaming platform and the business context for this data analytics and business intelligence project, focused on identifying content opportunities in the anime industry.

Developed from the perspective of LOOMIX, the project transforms publicly available anime catalog data into interactive visual insights to support content acquisition, studio partnership screening, and format strategy decisions.

The project was developed as part of the **Data Visualization and Dashboard Design** course at Tunis Business School, University of Tunis.

---

## Project Overview

LOOMIX aims to help its content strategy team make more informed decisions about anime content acquisition and development.

The dashboard addresses three main business questions:

1. **Genre Opportunities:** Which anime genres combine strong ratings with substantial audience interest, and which are experiencing increasing or decreasing release activity?
2. **Studio Partnerships:** Which animation studios demonstrate strong ratings, audience interest, and recent production activity?
3. **Format Strategy:** Which anime formats attract the greatest audience interest, and how have release patterns evolved over time?

## Why Anime?

Choosing the topic was also a personal decision. I wanted to work on something I already had some familiarity with and genuinely enjoyed, rather than exploring a completely unfamiliar subject. Anime felt like the perfect starting point: it was a topic I felt comfortable with, which gave me the confidence to approach the project while still leaving plenty of room to learn.

What made the experience even more enjoyable was discovering things I had never really thought about before: industry trends, audience preferences, studio performance, and the business decisions behind content selection.

It was a fun opportunity to combine a personal interest with data analysis and see a familiar subject from an entirely different perspective.

## Dashboard

The Power BI report consists of four interactive analytical pages:

| Page | Focus |
|---|---|
| Overview | Executive summary of anime content opportunities |
| Genres | Genre performance, audience interest, and production growth |
| Studios | Studio performance and potential partnership candidates |
| Formats & Time | Format distribution, audience interest, and release trends |

## Analytical Workflow

The project follows a complete data analytics workflow:

### 1. Data Collection
- Retrieved publicly available anime catalog data originating from MyAnimeList.
- Worked with three original datasets: anime, genres, and studios.

### 2. Data Preparation — Power Query
- Assessed data quality and handled missing values.
- Standardized titles and analytical fields.
- Applied business-scope exclusions.
- Normalized genre and studio associations using bridge tables.
- Prepared a dedicated calendar table.

### 3. Data Modeling
- Designed a star-schema-based model extended with bridge tables.
- Established relationships between fact, dimension, and association tables.
- Preserved one record per anime title in the central fact table.

### 4. DAX & Calculations

Developed measures covering:
- Catalog indicators and ratings.
- Rating reliability and catalog benchmarks.
- Time intelligence and year-over-year comparisons.
- Genre production growth.
- Studio activity and partnership screening.
- Format distribution and audience interest.

### 5. Dashboard Design
- Built four complementary Power BI pages.
- Integrated interactive filters, slicers, tooltips, drill-downs, and cross-filtering.
- Designed visuals to connect analytical findings with business decisions.

## Key Findings

The analysis produced several strategic insights:

- **Genre Opportunities:** Fantasy and Action were identified as priority genres for initial acquisition research.
- **Studio Partnerships:** Bind, White Fox, and WIT Studio emerged as potential partnership candidates.
- **Format Strategy:** TV remains an important part of the catalog, while ONA presents an opportunity for further exploration. Movies also serve a distinct strategic role.

## Tools & Technologies

- **Power BI Desktop** — Dashboard development and visualization.
- **Power Query** — Data cleaning and transformation.
- **DAX** — Measures, calculations, and analytical indicators.
- **Microsoft Excel / CSV** — Dataset handling.
- **GitHub** — Project documentation and version control.

## Repository Structure

```text
LOOMIX/
│
├── data/
│   └── raw/
│       ├── anime.csv
│       ├── genres.csv
│       └── studios.csv
│
├── dashboard/
│   ├── Loomix-Dashboard.pbix
│   └── screenshots/
│
├── docs/
│   ├── Data-Visualization-Report.pdf
│   ├── Project-Brief.pdf
│   └── loomix-logo.png
│
├── Presentation.pdf
├── README.md
└── .gitignore
```

## Data Source

The project uses the public Anime Dataset repository maintained by Mees van Dongen, with data originating from MyAnimeList.

- [Anime Dataset — GitHub](https://github.com/meesvandongen/anime-dataset)
- [MyAnimeList](https://myanimelist.net/)

The dataset represents a snapshot of publicly available catalog information and aggregated user interactions.

## Limitations

- List additions represent accumulated audience interest, not actual streaming views.
- Ratings and catalog information reflect the downloaded dataset snapshot.
- Studio activity classifications are based on recorded releases and do not independently confirm operational status.
- The analysis is an initial market-screening tool, not a complete licensing or financial evaluation.

## Future Improvements

Potential extensions include:
- Incorporating actual streaming-consumption data.
- Adding licensing costs and regional audience preferences.
- Integrating more recent production information.
- Comparing titles with similar release ages.

## Authors

**Bochra Messaoud**

Tunis Business School — University of Tunis
*Academic Project | Data Visualization and Dashboard Design | 2026–2027*
