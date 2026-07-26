# MOIST - Moderate Optical resolution Interferrometric Satellite Tracker

## What is this?
A satellite data pipeline that pulls Sentinel-1 SAR & Sentinel-2 optical data over an agricultural region(Tungabhadra) via Google Earth Engine, computes vegetation and moisture indices monthly across the kharif season, and generates a composite stress score that can feed into crop classification and irrigation advisory models.

## Background
This was built during a hackathon attempt for ISRO Bhartiya Antariksh Hackathon as an attempt to the problem statement : AI-Driven Automated Crop type, Moisture Stress Detection and irrigation advisory Across Growth Stages Using Moderate Resolution Spectral Signatures.

## Region of Interest
Tungabhadra Command Area- [WEST, SOUTH, EAST, NORTH = 76.2, 15.1, 76.8, 15.5], 
This area has a well developed canal system with over 3+ crops grown over the same patch of land making it most viable option for this study.

## Pipeline Overview
### Crop Type Classification
Uses multi-temporal Sentinel-2 optical imagery to identify the crop grown in each field across the Tungabhadra command area.
Spectral and textural features are extracted from monthly composites and fed into Random Forest model to generate a seasonal crop type map covering paddy, sugarcane, cotton and groundnut.

### Crop Phenology Tracking
Tracks how crops change throughout the kharif season by analysing time-series NDVI(Normalized Difference Vegetation Index) patterns across monthly composites. An LSTM model learns the temporal signature of each growth stage(sowing, vegetative, flowering & maturity) and maps each field to their current cropping stage.

### Moisture Stress Detection
Combines optical indices(NDVI anomaly, NDMI), SAR backscatter(VV/VH from Sentinel-1), and the phenology stage output to classify moisture stress at the field level. Stress is interpreted relative to growth stage rather than raw thresholds, the same index value means different things at sowing versus flowering. A composite wellness score is computed per pixel per month and fields are ranked by stress urgency to generate irrigation advisories.

## Data Sources
- Sentinel-2 : Optical imagery for vegetation indices (NDVI, NDMI) and crop classification
- Sentinel-1 : Microwave SAR data for all-weather moisture monitoring (VV/VH backscatter, RVI, SMI)

## Indices Computed
- NDVI(Normalized Difference Vegetation Index) : Measures vegetation health using the difference between near-infrared(B8) & red(B4) bands from Sentinel-2, values ranging from -1 to +1, where higher values indicate healthier and dense vegetation.

- NDMI(Normalized Difference Moisture Index) : Measure vegetation water content using green(B3) and shortwave infrared(B11) bands from Sentinel-2. Higher values indicate more moisture in the vegetation canopy. Used as an optical proxy for crop water stress.

- RVI(Radar Vegetation Index) : SAR derived vegetation index computed from Sentinel-1 VV and VH polarization bands in linear scale. Sensitive to crop canopy structure and volume scattering. Works during monsoon cloud cover when optical indices are unavailable due to the clouds obstructing the imagery.

- SMI(SAR Soil Moisture Index) : Percentile-normalized VV backscatter from Sentinel-1, scaled to 0-100. Higher VV backscatter in dB corresponding to wetter surface conditions. Provides all weather soil moisture estimation independent of cloud cover.

- Stress Score : Composite pixel-level stress indicator combining VCI (40%), NDMI wellness (30%), and SMI (30%), scaled 0-100 where 100 is maximum stress. Integrates both optical and SAR signals to produce a single monthly stress layer per field

## Tech Stack
- Google Earth Engine
- Python
- Geemap
- Google Colab
- Sentinel 1 and Sentinel 2

## Notebook Structure
| Cell | What it does |
|------|-------------|
| 1 | Authenticates and initializes Google Earth Engine with the project ID |
| 2 | Defines the Area of Interest (AOI) as a rectangle over Tungabhadra command area and prints its area in km² |
| 3 | Sets the kharif season date window (June to October 2025) |
| 4 | Cloud masking helper function using Sentinel-2 Scene Classification Layer (SCL)-keeps only vegetation, bare soil, and water pixels |
| 5 | Loads Sentinel-2 SR collection filtered by AOI, date range, and cloud percentage |
| 6 | Preflight check- compares ascending vs descending Sentinel-1 orbit passes per month, auto-selects the orbit with more coverage, warns about empty months |
| 7 | Builds monthly median composites for both Sentinel-1 and Sentinel-2, skipping months with no data |
| 8 | Adds NDVI and NDMI bands to each monthly Sentinel-2 composite |
| 9 | Adds SAR features (VH-VV dB difference and RVI in linear scale) to each monthly Sentinel-1 composite |
| 10 | Computes SMI by percentile-normalizing VV backscatter across the AOI and scaling to 0-100 |
| 11 | Visualizes NDVI for June and August on an interactive map |
| 12 | Visualizes NDMI for June and August on an interactive map |
| 13 | Visualizes SAR soil moisture (SMI) for June and August on an interactive map |
| 14 | Visualizes RVI for June and August to show crop canopy structure changes |
| 15 | Computes composite stress score per pixel per month by combining VCI, NDMI wellness, and SMI with weighted average |
| 16 | Exports all monthly GeoTIFFs (NDVI, stress, SMI) to Google Drive for offline model training |

## Results
<table>
  <tr>
    <td><img src="results/Screenshot 2026-07-26 161819.png" alt="Map 1" width="300"></td>
    <td><img src="results/Screenshot 2026-07-26 161842.png" alt="Map 2" width="300"></td>
  </tr>
  <tr>
    <td><img src="results/Screenshot 2026-07-26 161902.png" alt="Map 3" width="300"></td>
    <td><img src="results/Screenshot 2026-07-26 161922.png" alt="Map 4" width="300"></td>
  </tr>
</table>


## Next Steps (after satellite-only layer is verified)
1. Add ERA5-Land rainfall (GEE: `ECMWF/ERA5_LAND/DAILY_AGGR`) and a per-pixel 8-day rainfall total.
2. Add FAO-56 ET0 proxy from ERA5 (or use Hargreaves from temperature alone for prototype).
3. Add Kc table per crop × growth stage; classify first if labels are available.
4. Add SoilGrids TAW (root-zone, 1 m default) for physical deficit conversion.
5. Compute `D8d = ETc - P_eff - ΔS` and turn into Irrigate / Wait / Priority.

## Team
- Harsh Gupta
- Pranjal Singh
- Dibyojyoti Bhattacherjee
