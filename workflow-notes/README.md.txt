# Workflow Notes

## IFVIF Processing Workflow

The Integrated Flood Vulnerability and Impact Framework (IFVIF) was developed using a multi-stage remote sensing and spatial analysis workflow integrating flood exposure, environmental stress, and population vulnerability indicators.

---

## 1. Data Acquisition

Primary datasets used:

- Sentinel-1 SAR imagery
- Sentinel-2 MSI imagery
- WorldPop population data
- Bangladesh administrative boundary layers

Data processing and acquisition were conducted primarily through Google Earth Engine (GEE).

---

## 2. Sentinel-1 SAR Flood Detection

Flood inundation extent was derived using Sentinel-1 GRD VV/VH imagery.

Processing steps included:
- temporal filtering,
- backscatter differencing,
- threshold-based flood extraction,
- and masking of permanent water bodies using JRC surface water datasets.

Flooded regions were identified using a ΔBackscatter threshold approach.

---

## 3. Sentinel-2 NDVI Processing

Pre-flood and post-flood NDVI composites were generated to assess vegetation stress.

Workflow included:
- cloud filtering,
- median compositing,
- NDVI calculation,
- and ΔNDVI analysis.

Negative ΔNDVI values were interpreted as indicators of vegetation degradation and environmental stress.

---

## 4. Vulnerability Index Construction

The IFVIF composite Vulnerability Index (VI) integrated:
- SAR flood exposure (E_SAR),
- NDVI environmental stress (E_NDVI),
- and population sensitivity (S).

The framework used the following weighting structure:

VI = 0.35 × E_SAR + 0.35 × E_NDVI + 0.30 × S

All indicators were normalized using min-max normalization prior to integration.

---

## 5. Spatial Statistical Analysis

Spatial autocorrelation and hotspot analysis were conducted using GeoDa.

Methods applied:
- Global Moran’s I
- Getis-Ord Gi* hotspot analysis
- Queen contiguity spatial weights
- permutation-based significance testing

The analysis identified statistically significant vulnerability clusters within northeastern Bangladesh.

---

## 6. Validation and Interpretation

Framework outputs were evaluated through:
- hotspot consistency,
- SAR-NDVI overlap assessment,
- and sensitivity analysis under multiple weighting configurations.

The framework demonstrated strong spatial coherence between flood exposure and vegetation stress patterns.

---

## 7. Software and Tools

The workflow utilized:
- Google Earth Engine
- QGIS
- GeoDa
- Python
- Remote sensing methodologies
- Spatial statistical analysis techniques

---

## Research Objective

The IFVIF workflow was developed to support:
- climate resilience research,
- environmental intelligence,
- spatial flood vulnerability assessment,
- and sustainability-focused adaptation planning in Bangladesh.