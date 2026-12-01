# Reference data

This folder holds two sets of reference samples. The image data of Exercise 3 are in a separate Zenodo dataset (see below).

## 1. Teles Pires, Mato Grosso, Brazil, 2019 (main notebook, Exercises 1 and 2)

**File:** `Samples_2019.gpkg`, a GeoPackage with one point layer (`samples_2019`).

**License:** CC BY 4.0. Please cite the Zenodo record when using them (see the main README).

| Field | Description |
|---|---|
| `sample_id` | Unique sample identifier (1 to 175) |
| `class_code` | Numeric class code (1 to 6, table below) |
| `class` | Land use and land cover class name |
| `geometry` | Point, geographic coordinates WGS 84 (EPSG:4326) |

### Classes

| Code | Class | Samples |
|---|---|---|
| 1 | Irrigated agriculture (center pivot) | 29 |
| 2 | Rainfed agriculture | 30 |
| 3 | Water | 30 |
| 4 | Urban area | 30 |
| 5 | Native forest vegetation | 28 |
| 6 | Native herbaceous-shrub vegetation | 28 |
| | **Total** | **175** |

### Provenance

- **Region:** Teles Pires River basin, Mato Grosso, Brazil. The samples span 56.15° W to 55.48° W and 13.09° S to 12.74° S, about 73 × 40 km.
- **Reference year:** 2019 (agricultural year 2019/2020).
- **Collection method:** visual interpretation of images, following the protocol described in the methodology of Bendini et al. (2023).
- **Authors:** see [`CITATION.cff`](../CITATION.cff).
- **Note:** samples of the same class may be clustered in space. This is why the notebook compares random validation with spatial block validation.

### Protocol reference

Bendini, H. N., Fonseca, L. M. G., Bertolini, C. A., Mariano, R. F., Fernandes Filho, A. S., Fontenelle, T. H., Ferreira, D. A. C. (2023). Irrigated agriculture mapping in a semi-arid region in Brazil based on the use of Sentinel-2 data and Random Forest algorithm. *The International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences*, XLVIII-M-1-2023, 33–39. https://doi.org/10.5194/isprs-archives-XLVIII-M-1-2023-33-2023

## 2. Mogi-Mococa region, São Paulo, Brazil, 2014–2015 (Exercise 3)

**File:** `Samples_2014_2015.gpkg`, a GeoPackage with one point layer (`samples_2014_2015`). The same file, together with the Landsat EVI cube and the TIMESAT metrics, is in the Zenodo dataset [10.5281/zenodo.24730829](https://doi.org/10.5281/zenodo.24730829), from which Exercise 3 downloads it.

**License:** CC BY 4.0.

| Field | Description |
|---|---|
| `sample_id` | Unique sample identifier (1 to 100) |
| `legend_code` | Numeric code of the original legend (not unique per sample) |
| `Highlvl` | Class, level 1 of the hierarchical legend |
| `Medmlvl` | Class, level 2 |
| `Lowlevl` | Class, level 3 |
| `geometry` | Point, geographic coordinates WGS 84 (EPSG:4326) |

### Classes

| Highlvl | Medmlvl | Lowlevl | Samples |
|---|---|---|---|
| Semi-perennial | Semi-perennial | Sugarcane | 33 |
| Planted Forest | Planted Forest | Eucalyptus | 27 |
| Plantation | Plantation | Plantation | 22 |
| Forest | Forest | Forest | 6 |
| Grassland | Grassland | Grassland | 2 |
| Annual Agriculture | Triple | Corn+Soy+Wheat | 2 |
| Annual Agriculture | Crop+Winter Crop | Corn+Beans | 2 |
| Annual Agriculture | Crop+Second Crop | Corn+Corn | 2 |
| Annual Agriculture | Single+Noc | Corn+Regrowing | 3 |
| Annual Agriculture | Single+Noc | Corn+Sunflower | 1 |
| | | **Total** | **100** |

"Plantation" is mostly coffee, with some citrus. "Noc" means non-commercial crop.

### Provenance

- **Region:** Mogi-Mococa region, northeastern São Paulo state, Brazil. The samples span 47.08° W to 46.98° W and 22.16° S to 21.79° S.
- **Reference period:** agricultural year 2014/2015.
- **Image data (Zenodo dataset):** EVI from Landsat 7 ETM+ (LEDAPS) and Landsat 8 OLI (LaSRC) surface reflectance obtained from the USGS ESPA, cloud-masked with Fmask and gap-filled by an ensemble of Gaussian RBF kernels into an 8-day series (2014-08-01 to 2015-10-07; 30 m; UTM zone 23S, WGS 84), plus 13 TIMESAT metrics for two seasons. Landsat data courtesy of the U.S. Geological Survey.
- **Note:** some classes are very small (Grassland: 2 samples; Annual Agriculture: 10). Their accuracy is uncertain.

### Reference

Bendini, H. N., Fonseca, L. M. G., Schwieder, M., Körting, T. S., Rufin, P., Sanches, I. D. A., Leitão, P. J., & Hostert, P. (2019). Detailed agricultural land classification in the Brazilian cerrado based on phenological information from dense satellite image time series. *International Journal of Applied Earth Observation and Geoinformation*, 82, 101872. https://doi.org/10.1016/j.jag.2019.05.005
