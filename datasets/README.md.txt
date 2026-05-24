# Datasets

This folder documents the primary datasets used within the Integrated Flood Vulnerability Intelligence Framework (IFVIF) for the 2022 Bangladesh monsoon flood analysis.

The framework integrates:
- Sentinel-1 SAR imagery,
- Sentinel-2 multispectral imagery,
- WorldPop population datasets,
- and administrative boundary layers.

---

## 1. Sentinel-1 SAR

### Dataset
Copernicus Sentinel-1 Ground Range Detected (GRD)

### Purpose
Used for:
- flood inundation detection,
- SAR backscatter differencing,
- and physical flood exposure assessment.

### Specifications
- Sensor type: C-band SAR
- Spatial resolution: 10 m
- Polarizations: VV and VH
- Orbit mode: IW (Interferometric Wide)

### Temporal Windows
- Reference period: January–February 2022
- Flood period: June–July 2022

### Source
European Space Agency (ESA) Copernicus Program

---

## 2. Sentinel-2 MSI

### Dataset
Copernicus Sentinel-2 Level-2A Surface Reflectance

### Purpose
Used for:
- NDVI calculation,
- vegetation stress assessment,
- and ecological flood impact analysis.

### Specifications
- Spatial resolution: 10 m
- Bands used:
  - B4 (Red)
  - B8 (NIR)

### Temporal Windows
- Pre-flood: March–April 2022
- Post-flood: June–July 2022

### Source
European Space Agency (ESA) Copernicus Program

---

## 3. WorldPop Population Dataset

### Dataset
WorldPop Gridded Population Density (2020)

### Purpose
Used to represent:
- population exposure,
- socioeconomic sensitivity,
- and human vulnerability.

### Specifications
- Spatial resolution: ~100 m
- Country: Bangladesh

### Source
WorldPop Project

---

## 4. Administrative Boundary Data

### Dataset
FAO GAUL Administrative Boundaries

### Purpose
Used for:
- district-level aggregation,
- zonal statistics,
- and spatial analysis.

### Administrative Levels
- National boundary (ADM0)
- District boundary (ADM2)

### Source
FAO GAUL 2015

---

## 5. Auxiliary Datasets

### JRC Global Surface Water
Used for:
- permanent water masking,
- and flood false-positive reduction.

### SRTM DEM
Used for:
- slope masking,
- terrain filtering,
- and floodplain refinement.

---

## Data Processing Environment

Primary processing was conducted using:
- Google Earth Engine (GEE)
- QGIS
- GeoDa

---

## Research Context

The datasets were integrated to support:
- climate resilience analysis,
- flood vulnerability assessment,
- environmental intelligence,
- and geospatial sustainability research focused on Bangladesh.