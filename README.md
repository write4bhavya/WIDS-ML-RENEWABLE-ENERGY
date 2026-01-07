# ML-Based Solar Suitability Mapping

This repository contains work completed up to **Week 3** of the guided project  
**“ML Meets Sun and Wind: Smart Mapping for Renewable Energy Hotspots.”**

## Objective
To model **solar energy suitability** using a **regression-based approach**, where
a continuous physical variable (Global Horizontal Irradiance – GHI) is predicted
from satellite-derived terrain, climate, and land-surface features.

This avoids deployment-history bias associated with binary classification.

## Study Region
- Rajasthan, India

## Methodology Summary
- Satellite data preprocessing in Google Earth Engine
- Terrain feature extraction (DEM derivatives)
- Constraint masking using land cover and slope
- Supervised regression using Random Forest
- Continuous suitability surface generation

## Tools Used
- Google Earth Engine (JavaScript API)
- Satellite datasets (NASA POWER, ERA5, MODIS, SRTM, ESA WorldCover)
