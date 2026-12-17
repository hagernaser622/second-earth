# DAX reference
All measures of the report, as built. Table names: `FactPlanet`, `DimStar`, `DimDiscovery`, `DimYear`, `RefSolarSystem`.

## Counts and funnel

**Total Planets**

```dax
COUNTROWS(FactPlanet)
```

**Planets_ with Radius**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[RadiusEarth] <> BLANK () )
```

**Planets_Rocky Size**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[SizeClass] = "Rocky" )
```

**Rocky And In Zone**

```dax
CALCULATE (
    COUNTROWS ( FactPlanet ),
    FactPlanet[SizeClass] = "Rocky",
    FactPlanet[HZStatus] = "In zone"
)
```

**Baseline Candidates**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[IsBaselineCandidate] = TRUE () )
```

**Controversial**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[IsControversial] = TRUE () )
```

**Rocky Unknown HZ**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ),
    FactPlanet[SizeClass] = "Rocky", FactPlanet[HZStatus] = "Unknown" )
```

**Baseline Controversial**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ),
    FactPlanet[IsBaselineCandidate] = TRUE (), FactPlanet[IsControversial] = TRUE () )
```

**Stage Count**

```dax
SWITCH ( SELECTEDVALUE ( FunnelStages[Order] ),
  1, [Total Planets], 2, [Planets_ with Radius],
  3, [Planets_Rocky Size], 4, [Rocky And In Zone] )
```

## Data quality and uncertainty

**Missing Insolation %**

```dax
DIVIDE (
    CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[Insolation] = BLANK () ),
    [Total Planets]
)
```

**Missing RadiusEarth %**

```dax
DIVIDE (
    [Missing Radius],
    [Total Planets],blank()
)
```

**Missing MassEarth %**

```dax
DIVIDE (
    CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[MassEarth] = BLANK () ),
    [Total Planets]
)
```

**Missing Orbital Period %**

```dax
DIVIDE(
    CALCULATE(
        COUNTROWS(FactPlanet),
        ISBLANK(FactPlanet[OrbitalPeriodDays])
    ),
    [Total Planets]
)
```

**Missing Orbit Distance %**

```dax
DIVIDE(
    CALCULATE(
        COUNTROWS(FactPlanet),
        ISBLANK(FactPlanet[OrbitDistanceAU])
    ),
    [Total Planets]
)
```

**Missing Eccentricity %**

```dax
DIVIDE(
    CALCULATE(
        COUNTROWS(FactPlanet),
        ISBLANK(FactPlanet[Eccentricity])
    ),
    [Total Planets]
)
```

**Missing Equilibrium Temp %**

```dax
DIVIDE(
    CALCULATE(
        COUNTROWS(FactPlanet),
        ISBLANK(FactPlanet[EquilibriumTempK])
    ),
    [Total Planets]
)
```

**Missing Radius**

```dax
[Total Planets] - [Planets_ with Radius]
```

**Estimated Radius**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[RadiusSource] = "Estimated" )
```

**Estimated Mass**

```dax
CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[MassSource] = "Estimated" )
```

**Estimated Radius %**

```dax
DIVIDE ( [Estimated Radius], [Total Planets] )
```

**Estimated Mass %**

```dax
DIVIDE ( [Estimated Mass], [Total Planets] )
```

**Duplicate Planet Names**

```dax
COUNTROWS(FactPlanet)
    - DISTINCTCOUNT(FactPlanet[PlanetName])
```

**Missing By Variable**

```dax
SWITCH (
    SELECTEDVALUE ( MissingVars[Order] ),
    1, [Missing Insolation %],
    2, [Missing MassEarth %],
    3, [Missing Equilibrium Temp %],
    4, [Missing Eccentricity %],
    5, [Missing Orbit Distance %],
    6, [Missing Orbital Period %],
    7, [Missing RadiusEarth %]
)
```

## Candidate confidence

**High Confidence**

```dax
CALCULATE(
    [Baseline Candidates],
    FactPlanet[CandidateConfidence] = "High"
)
```

**Medium Confidence**

```dax
CALCULATE(
    [Baseline Candidates],
    FactPlanet[CandidateConfidence] = "Medium"
)
```

**Low Confidence**

```dax
CALCULATE(
    [Baseline Candidates],
    FactPlanet[CandidateConfidence] = "Low"
)
```

## Shortlist ranking and ranges

**Shortlist Rank**

```dax
VAR s = MAX ( FactPlanet[SortScore] )
RETURN IF ( NOT ISBLANK ( s ),
    COUNTROWS ( FILTER ( ALL ( FactPlanet[PlanetKey], FactPlanet[SortScore] ),
        FactPlanet[SortScore] > s ) ) + 1 )
```

**Radius Range**

```dax
VAR r = MAX ( FactPlanet[RadiusEarth] )
VAR lo = MAX ( FactPlanet[RadiusEarthLower] )
VAR hi = MAX ( FactPlanet[RadiusEarthUpper] )
RETURN IF ( NOT ISBLANK ( r ),
    IF ( ISBLANK ( lo ) && ISBLANK ( hi ),
        FORMAT ( r, "0.00" ) & " (no range reported)",
        FORMAT ( r, "0.00" ) & " (" & FORMAT ( r + lo, "0.00" ) & " to " & FORMAT ( r + hi, "0.00" ) & ")" ) )
```

**Insolation Range**

```dax
VAR r = MAX ( FactPlanet[Insolation] )
VAR lo = MAX ( FactPlanet[InsolationLower] )
VAR hi = MAX ( FactPlanet[InsolationUpper] )
RETURN IF ( NOT ISBLANK ( r ),
    IF ( ISBLANK ( lo ) && ISBLANK ( hi ),
        FORMAT ( r, "0.00" ) & " (no range reported)",
        FORMAT ( r, "0.00" ) & " (" & FORMAT ( r + lo, "0.00" ) & " to " & FORMAT ( r + hi, "0.00" ) & ")" ) )
```

## Planet vs Earth (drill-through page)

**Planet Name Title**

```dax
SELECTEDVALUE ( FactPlanet[PlanetName], "Pick a planet on The Shortlist" )
```

**Planet Value**

```dax
IF (
    HASONEVALUE ( FactPlanet[PlanetName] ),
    SWITCH (
        SELECTEDVALUE ( CompareMetrics[Order] ),
        1, MAX ( FactPlanet[RadiusEarth] ),
        2, MAX ( FactPlanet[Insolation] )
    )
)
```

**Earth Value**

```dax
IF ( HASONEVALUE ( FactPlanet[PlanetName] ), 1 )
```

## Dynamic titles and notes

**Census Title**

```dax
"We have found " & FORMAT ( [Total Planets], "#,##0" )
    & " worlds beyond our Sun. Only " & [Baseline Candidates] & " look like Earth"
```

**Gates Title**

```dax
"Two gates, size and light: only " & [Baseline Candidates] & " of "
    & FORMAT ( [Total Planets], "#,##0" ) & " worlds pass both"
```

**Shortlist Title**

```dax
FORMAT ( [Baseline Candidates], "0" ) & " of " & FORMAT ( [Total Planets], "#,##0" )
    & " planets pass the Earth-like gates"
```

**Shortlist Subtitle**

```dax
VAR tier1Count = CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[ShortlistTier] = 1 )
VAR flaggedCount = CALCULATE ( COUNTROWS ( FactPlanet ), FactPlanet[ShortlistTier] = 6 )
RETURN "Look first at the " & tier1Count & " with the strongest evidence. "
    & flaggedCount & " more are flagged: their existence is debated."
```

**Transit Share**

```dax
DIVIDE ( CALCULATE ( [Total Planets], DimDiscovery[DiscoveryMethod] = "Transit" ), [Total Planets] )
```

**Bias Note**

```dax
"Transit finds " & FORMAT ( [Transit Share], "0%" )
    & " of all planets. It favors big planets close to their stars, so our census is biased."
```

**Rocky Share**

```dax
DIVIDE ( [Planets_Rocky Size], [Planets_ with Radius] )
```

**Rocky Note**

```dax
FORMAT ( [Rocky Share], "0%" ) & " of planets with a known size are rocky, like Earth."
```

## Calculated columns (FactPlanet)

**ShortlistTier**: evidence-first grouping of the 21 baseline candidates. Tier 6 is checked before the others, so a debated planet is never ranked above its evidence.

```dax
ShortlistTier =
SWITCH( TRUE(),
  FactPlanet[IsBaselineCandidate] = FALSE(), BLANK(),
  FactPlanet[IsControversial] = TRUE(), 6,
  FactPlanet[CandidateConfidence] = "High" && FactPlanet[HZCertainty] = "Entirely in zone" && FactPlanet[RockyCertainty] = "Entirely rocky size", 1,
  FactPlanet[CandidateConfidence] = "Medium" && FactPlanet[HZCertainty] = "Entirely in zone" && FactPlanet[RockyCertainty] = "Entirely rocky size", 2,
  FactPlanet[CandidateConfidence] = "Medium" && FactPlanet[RockyCertainty] = "Entirely rocky size", 3,
  FactPlanet[CandidateConfidence] = "Medium", 4,
  FactPlanet[CandidateConfidence] = "Low", 5,
  BLANK() )
```

**SortScore**: tier first, Earth Similarity breaks ties inside a tier.

```dax
SortScore =
IF( NOT ISBLANK( FactPlanet[ShortlistTier] ) && NOT ISBLANK( FactPlanet[EarthSimilarity] ),
    ( 7 - FactPlanet[ShortlistTier] ) + FactPlanet[EarthSimilarity] )
```

**Tier Label**: readable names for legends and slicers (sorted by `ShortlistTier`).

```dax
Tier Label =
SWITCH (
    FactPlanet[ShortlistTier],
    1, "Strongest evidence",
    2, "Medium, firmly in zone",
    3, "Zone edge uncertain",
    4, "Size uncertain",
    5, "Low confidence",
    6, "Existence debated",
    BLANK ()
)
```

## Helper tables

**CompareMetrics** (rows of the Planet vs Earth chart)

```dax
CompareMetrics =
DATATABLE (
    "Metric", STRING,
    "Order", INTEGER,
    { { "Size (Earth radii)", 1 }, { "Starlight (Earth = 1)", 2 } }
)
```

**MissingVars** (rows of the missing-data chart)

```dax
MissingVars =
DATATABLE (
    "Measurement", STRING,
    "Order", INTEGER,
    { { "Insolation", 1 }, { "Mass", 2 }, { "Equilibrium temp.", 3 },
      { "Eccentricity", 4 }, { "Orbit distance", 5 }, { "Orbital period", 6 }, { "Radius", 7 } }
)
```

**FunnelStages** (rows of the funnel; stage names as shown in the report)

```dax
FunnelStages =
DATATABLE (
    "Stage", STRING,
    "Order", INTEGER,
    { { "All confirmed planets", 1 }, { "Size known", 2 }, { "Rocky size", 3 }, { "Rocky and in zone", 4 } }
)
```
