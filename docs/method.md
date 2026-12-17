# Method

## Question
Where should a flagship space telescope look first? Two audiences: the public (The Census) and a selection board (the other pages).

## Data model
One fact table and four dimensions, loaded from CSV files.

| Table | Role |
|---|---|
| `FactPlanet` | one row per planet, about 40 columns |
| `DimStar` | star temperature, spectral class, distance, habitable-zone limits |
| `DimDiscovery` | discovery method, facility, telescope, mission |
| `DimYear` | year, decade, era |
| `RefSolarSystem` | the 8 Solar System planets, a disconnected reference table used for sanity checks |

Relationships: `FactPlanet` to `DimStar`, `DimDiscovery` and `DimYear`.

Each measurement (radius, mass, insolation and others) comes with an upper and a lower bound. **Lower bounds are stored as negative numbers**, so a range is `value + lower` to `value + upper`.

## Definitions
- **Rocky size:** 0.5 to 1.6 Earth radii
- **Habitable zone:** the distance from a star where liquid water could exist, from the star's temperature
- **Baseline candidate:** rocky size and inside the zone (21 planets)
- **Controversial:** flagged by the archive as having a debated existence (58 in the catalog, 3 among the 21)

## Funnel

| Stage | Planets |
|---|---|
| All confirmed planets | 6,470 |
| With a known radius | 6,420 |
| Rocky size | 1,207 |
| Rocky and in the zone | 21 |

## Ranking
1. Group each candidate into an evidence tier (1 to 6, see the README). A debated planet is always Tier 6.
2. `SortScore = (7 - tier) + EarthSimilarity`, so tier decides first and Earth Similarity orders planets inside a tier.
3. Rank by `SortScore`.

`EarthSimilarity` is the organizers' score (from radius and insolation), not NASA's.

## Uncertainty and missing data
- Ranges are shown for radius and starlight. Where the archive reports no range, the report says "no range reported". 9 of the 21 candidates have no published size range.
- Source flags are kept: radius is measured for 4,871 planets and estimated for 1,544; mass is measured for 3,167 and estimated for 3,034.
- Missing values are labelled **Unknown**, never guessed. 80 rocky planets have an unknown habitable-zone verdict and are not ranked.
- No data values were changed.

## Findings about the data
- Transit finds 74% of planets and favors big planets close to their stars.
- The 9 Low-confidence candidates all have an estimated radius, a measured mass and no radius range. They are radial-velocity detections, so their confidence reflects how they were found, not how unlikely they are.
- Kepler-1652 b (1.60, range 1.42 to 1.78) and TOI-715 b (1.55, range 1.49 to 1.61) straddle the 1.6 rocky limit.

## Limitations
- No atmosphere data: these are candidates, not confirmed habitable worlds.
- Earth Similarity is not NASA's. Tier rules are my own judgment.
- The census is biased by the detection method.

## Design decisions
- One headline per page that states the result, not the chart type.
- Analysis pages carry charts only. All explanatory text lives on the Mission Report page.
- Green marks what passes a gate, purple is everything else.
