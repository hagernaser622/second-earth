![Second Earth Selection Board](design/banner.png)
# 🪐 Second Earth Selection Board
> **Where should a flagship space telescope look first?**

A Power BI report that screens **6,470 confirmed exoplanets**, defines what "Earth-like" means, and shortlists **21 candidates**. They are ranked by how strong the evidence is, and the uncertainty of every value is shown, not hidden.

Built from the *Find Us a Second Earth* brief (Power BI DataViz World Championships, Round 2). This is a personal portfolio project, not a contest entry.

![Cover](screenshots/01-launch.png)

---

## ✦ Key findings

| | |
|---|---|
| **6,470** | confirmed planets in the archive (frozen 15 Nov 2026) |
| **1,207** | have a rocky size (0.5 to 1.6 Earth radii), about 19% of planets with a known size |
| **21** | are rocky **and** inside their star's habitable zone (0.3% of all planets) |
| **3** | have the strongest evidence (Tier 1): Kepler-1649 c, Kepler-1229 b, Kepler-62 f |
| **74%** | of planets were found by one method (transit), which favors big planets close to their stars, so the census is biased |
| **47% / 24%** | of masses / radii are estimated, not measured. They are kept and labelled |
| **80** | rocky planets could not be judged because their starlight is unknown |

**No atmosphere data exists in this dataset.** The 21 are candidates for atmosphere study, not confirmed habitable worlds.

---

## ✦ The report (cover + five pages)

The report is a journey: it starts simple for a general audience and gets more detailed on each page.

### 1. The Census (general audience)
How many worlds we have found, when, and how.

![Census](screenshots/02-census.png)

### 2. Filter Gates
Two gates, size and light: only 21 of 6,470 worlds pass both.

![Filter Gates](screenshots/03-filter-gates.png)

### 3. The Shortlist
The 21 candidates, ranked by evidence first. Slicers filter by evidence tier and habitable-zone certainty.

![Shortlist](screenshots/04-shortlist.png)

### 4. Planet Profile (drill-through)
Right-click any planet in the Shortlist, then **Drill through**, to compare its size and starlight with Earth (Earth = 1) and see its uncertainty ranges.

![Planet Profile](screenshots/06-planet-profile.png)

### 5. Mission Report
Recommendations, how the planets were chosen, the limits of the analysis, and how much data is missing.

![Mission Report](screenshots/05-mission-report.png)

---

## ✦ How "Earth-like" is defined

I defined it from a small informal survey (people described Earth-like by size, type, light and atmosphere) and what the data can actually support:

1. **Gate 1, size:** rocky size, 0.5 to 1.6 Earth radii
2. **Gate 2, light:** inside the star's habitable zone
3. **Ranking:** evidence first (archive confidence, plus how certain the size and zone are), then similarity to Earth

| Tier | Meaning | Planets |
|---|---|---|
| 1 | High confidence, firmly in zone and rocky | 3 |
| 2 | Medium confidence, firmly in zone and rocky | 3 |
| 3 | Medium confidence, rocky, zone edge uncertain | 3 |
| 4 | Medium confidence, rocky size uncertain | 2 |
| 5 | Low confidence | 7 |
| 6 | Flagged: existence is debated | 3 |

Atmosphere is the fourth thing people mentioned, but it is not in the data, so it is listed as a limitation and as the telescope's job.

**A sanity check worth knowing:** Earth Similarity is not habitability. In the Solar System, Venus scores higher than Mars on Earth Similarity (0.78 vs 0.65), yet Venus is far too hot. That is why the ranking puts evidence first.

---

## ✦ Tools and techniques

- **Power BI Desktop**, **DAX** (measures, calculated columns, helper tables)
- Dynamic titles written as measures, so each headline updates with the data
- Slicers, drill-through, page navigation
- A custom dark **theme** (JSON) and custom backgrounds

## ✦ Repository

```
second-earth-powerbi/
├── screenshots/     report pages
├── design/          theme JSON and background images
└── docs/
    ├── method.md        data model, definitions, ranking, limits
    └── dax-measures.md  every measure, column and helper table
```

## ✦ Data

NASA Exoplanet Archive, snapshot frozen 15 Nov 2026. The dataset and the `.pbix` file are not included in this repository. Get the data from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu).

## ✦ Author

**Hager Naser**, data analyst
GitHub: [@hagernaser622](https://github.com/hagernaser622)
LinkedIn post: [ADD-LINK-HERE](ADD-LINK-HERE)
