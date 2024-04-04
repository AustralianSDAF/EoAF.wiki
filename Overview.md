# Purpose
The **Eyes on Australian Forests** project aims to provide a robust tool for the ingestion, visualisation and analysis of multispectral space-based imagery. It facilitates the extraction of valuable vegetation health metrics from publicly available APIs, enabling standardised products and information metrics such as the Normalised Difference Vegetation Index (NDVI), Normalised Difference Moisture Index (NDMI) and Normalised Burn Ratio (NBR). By ingesting data from multiple satellite sources, this tool reduces spatial and temporal gaps in forest imagery coverage nationwide and allows for cross-calibration between sensors.

# Features
## Supported Imagery Sources
The project initially focuses on incorporating data from:
- Landsat 8-9 ([Digital Earth Australia](https://knowledge.dea.ga.gov.au/data/product/dea-surface-reflectance-nbart-landsat-8-oli-tirs/?tab=overview))
- Sentinel-2 ([Digital Earth Australia](https://knowledge.dea.ga.gov.au/data/product/dea-surface-reflectance-nbart-sentinel-2a-msi/?tab=overview))
- VIIRS ([AppEEARS](https://appeears.earthdatacloud.nasa.gov/))

Future phases will explore additional sources such as ASTER, EnMAP, MODIS, PROBA-V, and ECOSTRESS aboard the International Space Station. The choice of Landsat, Sentinel 2 and VIIRS is based on their higher temporal and spatial resolution, enabling more detailed analysis.

## Analysis Capabilities
The repository provides tools for analysing imagery, underpinned by spatial datasets delineating the forests of Australia and differentiating between natural bushland, plantation and commercial forestry, and other forest types. The information derived from the Earth Observation datasets would enable many avenues of forest wellbeing to be explored, such as: the spatial variation of forest health; the quantitative impacts of forest management practices; and identification of regions where stress due to climate induced rainfall reduction or human-impact induced groundwater level change has impacted water availability.