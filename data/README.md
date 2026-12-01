# Reference samples: Teles Pires, Mato Grosso, Brazil, 2019

**File:** `Samples_2019.gpkg`, a GeoPackage with one point layer (`samples_2019`).

**License:** CC BY 4.0. Please cite the Zenodo record when using them (see the main README).

| Field | Description |
|---|---|
| `sample_id` | Unique sample identifier (1 to 175) |
| `class_code` | Numeric class code (1 to 6, table below) |
| `class` | Land use and land cover class name |
| `geometry` | Point, geographic coordinates WGS 84 (EPSG:4326) |

## Classes

| Code | Class | Samples |
|---|---|---|
| 1 | Irrigated agriculture (center pivot) | 29 |
| 2 | Rainfed agriculture | 30 |
| 3 | Water | 30 |
| 4 | Urban area | 30 |
| 5 | Native forest vegetation | 28 |
| 6 | Native herbaceous-shrub vegetation | 28 |
| | **Total** | **175** |

## Provenance

- **Region:** Teles Pires River basin, Mato Grosso, Brazil. The samples span 56.15° W to 55.48° W and 13.09° S to 12.74° S, about 73 × 40 km.
- **Reference year:** 2019 (agricultural year 2019/2020).
- **Collection method:** visual interpretation of images, following the protocol described in the methodology of Bendini et al. (2023).
- **Authors:** see [`CITATION.cff`](../CITATION.cff).
- **Note:** samples of the same class may be clustered in space. This is why the notebook compares random validation with spatial block validation.

## Protocol reference

Bendini, H. N., Fonseca, L. M. G., Bertolini, C. A., Mariano, R. F., Fernandes Filho, A. S., Fontenelle, T. H., Ferreira, D. A. C. (2023). Irrigated agriculture mapping in a semi-arid region in Brazil based on the use of Sentinel-2 data and Random Forest algorithm. *The International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences*, XLVIII-M-1-2023, 33–39. https://doi.org/10.5194/isprs-archives-XLVIII-M-1-2023-33-2023
