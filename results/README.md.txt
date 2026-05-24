# Results

## Overview

This folder contains selected outputs and analytical findings generated using the Integrated Flood Vulnerability and Impact Framework (IFVIF) for Bangladesh.

The results integrate:
- Sentinel-1 SAR flood detection,
- Sentinel-2 NDVI vegetation stress analysis,
- population vulnerability,
- and spatial statistical methods.

---

## 1. SAR-derived Flood Extent

Sentinel-1 backscatter change detection revealed major flood inundation concentrated within northeastern Bangladesh, particularly across the Sylhet–Sunamganj haor basin.

Additional flood fringe extensions were observed along:
- the Brahmaputra-Jamuna corridor,
- and central river systems.

Flooded areas were identified using:
ΔBackscatter < −3 dB

Permanent water bodies were masked using the JRC surface water dataset.

---

## 2. NDVI Vegetation Stress Analysis

Post-flood ΔNDVI analysis revealed severe vegetation stress within northeastern Bangladesh.

The most significant ecological degradation was observed across:
- Sylhet,
- Sunamganj,
- and adjacent haor regions.

Approximately 25–30% of national territory exhibited substantial vegetation decline following flood exposure.

The analysis also demonstrated that NDVI stress extended beyond SAR-confirmed inundation boundaries in some regions, indicating persistent post-recession waterlogging and ecological stress.

---

## 3. IFVIF Composite Vulnerability Index

The IFVIF Vulnerability Index identified three major vulnerability zones:

### High Vulnerability (VI > 0.6)
Approximately 22% of national territory, concentrated primarily within northeastern Bangladesh.

### Moderate Vulnerability (VI = 0.4–0.6)
Approximately 47% of national territory across central Bangladesh.

### Low Vulnerability (VI < 0.4)
Approximately 31% of national territory, primarily across southern and southeastern Bangladesh.

The framework demonstrated that integrating SAR and NDVI components produced more coherent vulnerability delineation than NDVI-only approaches.

---

## 4. Moran’s I Spatial Autocorrelation

Global Moran’s I analysis demonstrated statistically significant positive spatial autocorrelation:

- Moran’s I = 0.782
- z-score = 47.3
- p < 0.001

The results indicate strong spatial clustering of flood vulnerability patterns rather than random geographic distribution.

Spatial analysis was conducted using:
- GeoDa v1.20
- Queen contiguity spatial weights
- 999 Monte Carlo permutations

---

## 5. Getis-Ord Gi* Hotspot Analysis

The hotspot analysis identified two statistically significant high-vulnerability clusters:

### Primary Hotspot
Sylhet–Sunamganj haor basin complex.

### Secondary Hotspot
Surma-Kushiyara river corridor.

Coldspots were identified within:
- the Chittagong Hill Tracts,
where flood exposure and population density remained comparatively low.

---

## 6. Cross-validation Results

Spatial overlay analysis demonstrated that approximately:

73% of IFVIF high-vulnerability pixels (VI > 0.6)

fell within SAR-confirmed flood inundation boundaries.

The remaining 27% primarily represented areas experiencing:
- post-recession waterlogging,
- persistent vegetation stress,
- and delayed ecological recovery.

---

## 7. Sensitivity Analysis

Sensitivity testing across four weighting configurations demonstrated high spatial stability of primary vulnerability hotspots.

The northeastern haor basin remained consistently identified as the dominant high-vulnerability cluster under all tested scenarios.

The analysis confirmed the robustness of the IFVIF framework under varying environmental and socioeconomic weighting assumptions.

---

## Key Findings

- Strong spatial clustering of flood vulnerability exists across northeastern Bangladesh.
- SAR and NDVI provide complementary environmental intelligence rather than redundant information.
- The integration of flood exposure, vegetation stress, and population sensitivity improves vulnerability detection accuracy.
- The IFVIF framework demonstrates strong agreement with reported flood impact records from BDMIC and OCHA.

---

## Research Significance

The results demonstrate the potential of integrating:
- remote sensing,
- spatial intelligence,
- and environmental vulnerability analysis

for climate resilience assessment and sustainability-focused flood risk research in Bangladesh.