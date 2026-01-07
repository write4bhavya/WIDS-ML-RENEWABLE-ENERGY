## Problem Definition
Identify suitable locations for utility-scale solar PV installations
by modeling **solar irradiance (GHI)** as a continuous function of
terrain, climate, and land-surface variables.

## Why Regression?
Binary classification replicates historical deployment.
Regression captures **physical solar potential**.

## Feature Set
- Slope
- Aspect
- Elevation
- Land Cover
- Cloud Fraction
- Surface Albedo
- Wind Speed
- Surface Roughness Length (optional)

## Constraint Masking
Excluded areas:
- Water bodies
- Dense forests
- Urban regions
- Slopes > 15°
