# Alberta Agricultural Lands Grass Curing Analysis

## Overview
This report documents the workflow, code, and scientific rationale for mapping monthly grass curing (GC) values across Alberta's agricultural lands using the Annual Crop Inventory (ACI), NDVI, and Bare Soil Index (BSI). The process integrates multi-year crop classification, remote sensing indices, and literature-based fire behavior parameters to produce a robust, pixel-level GC dataset for fire modeling and risk assessment.


## Workflow Summary
## Parameter Justifications and Methodological Choices

### Bare Soil Index (MBI) Threshold
We use MBI > 0.27 as the threshold to mask bare soil pixels. This value is supported by literature (see Pettinari & Chuvieco, 2017) and local empirical analysis, which shows that MBI values above 0.27 reliably separate bare or sparsely vegetated surfaces from actively growing crops. Masking these pixels ensures GC is only calculated for areas with sufficient vegetative cover.

### Spring Months Selection
April and May are chosen to represent spring (NDVI_spring) because, in Alberta, these months typically capture the peak green-up period for annual crops and grasslands, before significant senescence or harvest begins. Using these months provides a consistent anchor for GC calculations and aligns with agricultural and fire management calendars.

### Relative GC Value Calculation
GC values for each month are calculated using the formula:

  GC_m = GC_spring * (NDVI_max - NDVI_m) / (NDVI_max - NDVI_spring)

This approach quantifies curing as the relative decline in NDVI from its spring anchor, scaled by a literature-based GC_spring value for each crop category. If the denominator is zero (no NDVI change between spring and max), we fallback to NDVI_max - NDVI_min to avoid division errors and ensure a meaningful result.

### Clamping GC Values to 0–1
After calculation, GC values are clamped to the range [0, 1]. This ensures all outputs are physically plausible (no negative curing, no values above fully cured) and compatible with fire behavior models, which expect GC as a fraction between 0 (uncured) and 1 (fully cured).

These choices are based on best practices in remote sensing, fire science, and Alberta-specific crop phenology.

### 1. ACI Review and Modal Crop Classification
- **Script:** `ACI_Modal.js`
- **Process:**
  - Extracted ACI for the 5 most recent years.
  - Calculated the modal (most frequent) ACI code per pixel, with decision rules to resolve non-crop pixels using the most recent year if needed.
  - Mapped raw ACI codes to 7 main crop fuel categories using the `aciToCropFuel` dictionary:
    1. Cereals/Wheats
    2. Oilseeds
    3. Pulses
    4. Vegetables
    5. Fruits/Orchards
    6. Fallow
    7. Other Crops
- **Output:** Multi-band raster with modal ACI, final ACI, and crop fuel category per pixel.

### 2. NDVI Calculation for Crop Areas
- **Data:** NASA HLS (Landsat & Sentinel) NDVI, 2024.
- **Script:** `Agri_NDVI_Temporal.js`
- **Process:**
  - Mapped ACI codes to crop fuel categories (see above).
  - Masked NDVI calculation to crop pixels (categories 1–7).
  - Computed monthly NDVI for each pixel using merged HLS imagery.
- **Output:** 12-band NDVI raster (one per month) for cropland pixels.

### 3. Bare Soil Index (BSI/MBI) Calculation
- **Data:** NASA HLS (Landsat & Sentinel), 2024.
- **Script:** `ACI_BSI_calculation.js`
- **Process:**
  - Calculated monthly MBI (Bare Soil Index) for crop pixels using NIR and SWIR bands.
  - Masked to crop coverage.
- **Output:** 12-band MBI raster (one per month) for cropland pixels.

### 4. Stacking and Literature Review
- **Stacked Data:**
  - 1 band: Crop Fuel Category (modal ACI)
  - 12 bands: Monthly NDVI
  - 12 bands: Monthly MBI
- **Literature Review:**
  - Assigned spring GC anchor values for each crop category based on fire behavior studies (Cruz et al., Taylor et al., Pettinari & Chuvieco, Fernandes et al.).
  - Table of GC anchors and FBP fuel types included.

### 5. Monthly Grass Curing (GC) Calculation
- **Script:** `generate_monthly_gc.py`
- **Process:**
  - For each pixel in cropland (ACI category 1–7):
    - NDVI_spring = mean(NDVI_Apr, NDVI_May)
    - NDVI_max = max(NDVI_1..12), NDVI_min = min(NDVI_1..12)
    - GC_spring = literature-based anchor for crop category
    - GC_m = clamp(GC_spring * (NDVI_max - NDVI_m) / (NDVI_max - NDVI_spring), 0, 1)
    - If denominator is zero, fallback to NDVI_max - NDVI_min
    - Mask: If MBI_m > 0.27 or ACI not in 1–7, set GC_m = NA
- **Output:** 12-band GC raster (monthly), values 0–1, NA for masked pixels.

### 6. Intermediate and Final Data Handling
- **Intermediate:** Optionally saved block-wise GC arrays as `.npz` for efficiency.
- **Final:** Converted `.npz` to GeoTIFF using `npz_to_tiff_conversion.py`.
- **Location:** All scripts and outputs stored in `C:/Users/nkarimi/Desktop/NimaKarimi.repo/AB_Agriland_FuelID`

---

## Scientific Rationale and Literature

| ACI Class         | FBP Fuel Type | Literature & Notes | GC Anchor (Spring) |
|-------------------|--------------|--------------------|--------------------|
| Wheats            | O1-b/a       | Cruz et al. (2020) | 0.90 (0.80–1.00)   |
| Cereals           | O1-b         | Cruz et al. (2020) | 0.90 (0.80–1.00)   |
| Oilseeds          | O1-a/NB      | Pettinari & Chuvieco (2017) | 0.30 (0.20–0.40) |
| Pulses            | O1-a         | Taylor et al. (2023) | 0.55 (0.40–0.70)   |
| Vegetables        | NB/O1-a      | Inferred           | 0.35 (0.20–0.60)   |
| Fruits/Orchards   | O1-a         | Inferred           | 0.40 (0.30–0.60)   |
| Fallow            | O1-a         | Fernandes et al. (2009) | 0.60 (0.40–0.80) |
| Other Crops       | O1-a         | Fernandes et al. (2009) | 0.50 (0.40–0.70) |

- Masking: GC not calculated for non-crop, bare soil (MBI > 0.27), or missing data.
- NA values propagate in outputs and summaries.
- Literature PDFs stored in `docs/pdf_texts`.

---

## Scripts and Data Locations
- **Modal ACI & Crop Category Mapping:** `ACI_Modal.js`
- **NDVI Calculation:** `Agri_NDVI_Temporal.js`
- **MBI Calculation:** `ACI_BSI_calculation.js`
- **Monthly GC Calculation:** `generate_monthly_gc.py`
- **NPZ to TIFF Conversion:** `npz_to_tiff_conversion.py`
- **All files and outputs:** `C:/Users/nkarimi/Desktop/NimaKarimi.repo/AB_Agriland_FuelID`

---

## Implementation Notes
- All processing is block-based for memory efficiency.
- Final outputs are 12-band GeoTIFFs (monthly GC values).
- Masking and clamping ensure robust, interpretable results.
- All code and documentation are versioned and stored locally.

---

## References
- Cruz, M.G., et al. (2020). Fire behavior in wheat and cereal crops.
- Taylor, S.W., et al. (2023). Grass curing and fire spread.
- Pettinari, M.L., & Chuvieco, E. (2017). Fuelbed characteristics and fire behavior.
- Fernandes, P.M., et al. (2009). Fire spread in fallow fields.

---

## Contact
For questions or further details, contact Nima Karimi or refer to the scripts and documentation in the project directory.
