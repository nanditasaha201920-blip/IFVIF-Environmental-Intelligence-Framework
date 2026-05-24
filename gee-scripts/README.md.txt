# Google Earth Engine Scripts

This folder contains the full Google Earth Engine (GEE) implementation of the Integrated Flood Vulnerability Intelligence Framework (IFVIF) developed for the 2022 Bangladesh monsoon flood event.

The codebase integrates:
- Sentinel-1 SAR flood inundation detection,
- Sentinel-2 NDVI vegetation stress analysis,
- WorldPop population exposure,
- spatial hotspot analysis,
- and composite vulnerability index generation.

---

## Main Workflow Components

### MODULE 0 — AOI Setup
Defines:
- Bangladesh Area of Interest (AOI),
- temporal windows,
- visualization palettes,
- and normalization functions.

---

### MODULE 1 — Sentinel-1 SAR Flood Detection

Implements:
- SAR backscatter differencing,
- Lee speckle filtering,
- flood thresholding,
- permanent water masking,
- and binary flood extent generation.

Output:
- E_SAR flood exposure layer.

---

### MODULE 2 — Sentinel-2 NDVI Stress Analysis

Implements:
- cloud masking,
- NDVI compositing,
- temporal NDVI differencing,
- vegetation stress detection,
- and ecological damage assessment.

Output:
- E_NDVI environmental stress layer.

---

### MODULE 3 — Population Vulnerability Layer

Integrates:
- WorldPop population density,
- normalization,
- and population sensitivity analysis.

Output:
- S_norm population vulnerability layer.

---

### MODULE 4 — IFVIF Vulnerability Index

Constructs the composite IFVIF Vulnerability Index using:

VI = 0.35 × E_SAR + 0.35 × E_NDVI + 0.30 × S

The module also includes:
- hotspot proxy analysis,
- sensitivity testing,
- and district-level vulnerability statistics.

---

### MODULE 5 — Export Processing

Exports:
- GeoTIFF outputs,
- district-level statistics,
- hotspot layers,
- and validation datasets.

The workflow supports:
- GeoDa spatial autocorrelation analysis,
- Moran’s I calculation,
- and Getis-Ord Gi* hotspot assessment.

---

## Software and Platforms

The framework was developed using:
- Google Earth Engine (GEE)
- QGIS
- GeoDa
- Sentinel-1 SAR
- Sentinel-2 MSI
- WorldPop datasets

---

## Research Purpose

The IFVIF framework was developed to support:
- climate resilience research,
- environmental intelligence,
- flood vulnerability assessment,
- geospatial risk analysis,
- and sustainability-focused adaptation planning in Bangladesh.

---

## Repository Context

This repository represents an integrated environmental intelligence workflow combining:
- remote sensing,
- spatial statistics,
- vulnerability assessment,
- and climate-focused geospatial analysis.

The framework was developed as part of ongoing research into flood vulnerability and environmental resilience in climate-sensitive regions.