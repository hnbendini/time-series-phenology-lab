# Time Series Phenology Lab

**From data cube to map: satellite image time series, phenology and classification with the Brazil Data Cube**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hnbendini/time-series-phenology-lab/blob/main/notebooks/time_series_phenology_lab.ipynb)

A teaching notebook (Python, Google Colab) that walks through the complete workflow of land use and land cover mapping with satellite image time series from the [Brazil Data Cube](https://github.com/brazil-data-cube) (BDC).

It comes with 175 reference samples: Teles Pires region, Mato Grosso, Brazil, 2019, in six classes. The samples were obtained by visual interpretation following the protocol of [Bendini et al. (2023)](https://doi.org/10.5194/isprs-archives-XLVIII-M-1-2023-33-2023).

Originally prepared for the Digital Image Processing course of the Graduate Program in Remote Sensing at INPE (Brazil).

## What the notebook does

```
samples ──► cube extent ──► download (BDC STAC) ──► cloud mask ──► raw cube
sample time series ──► choice of smoothing (Whittaker) and of the season detection rule
smoothed cube ──► per-pixel metrics ──► metrics at the points ──► Random Forest ──► validation ──► map
```

- **Data cube:** CBERS-4/WFI, 16-day composites at 64 m, or Sentinel-2 at 10 m for small areas. The extent is defined by the samples.
- **Smoothing:** gaps filled in time, then the Whittaker smoother (implementation by Werts, 2017).
- **Per-pixel metrics:**
  - statistical (mean, standard deviation, minimum, maximum, amplitude, AMD);
  - polar areas per quadrant (Q1 to Q4 of the agricultural year);
  - number of seasons, with the start and end of each, from a simple rule explained step by step.
- **Classification:** Random Forest with random and spatial block cross-validation, a GeoTIFF map and the mapped area per class.

## How to use

1. Click **Open in Colab** above.
2. Run the cells in order. The samples are read directly from this repository; no Google Drive is needed.
3. To use **your own samples**, change `SAMPLES_PATH` in the parameter cell. Use a shapefile or GeoPackage of points with a class column, given in `CLASS_COLUMN`, and update the class names in the `color` dictionary.

To run it locally: `pip install -r requirements.txt` and open the notebook in Jupyter.

## Repository contents

| Path | Contents |
|---|---|
| [`notebooks/`](notebooks/) | The notebook |
| [`data/`](data/) | Reference samples (GeoPackage, 175 points) and their description |
| [`LICENSE`](LICENSE) | Code license (MIT) |
| [`LICENSE-DATA-AND-TEXT.md`](LICENSE-DATA-AND-TEXT.md) | License of the samples, text and figures (CC BY 4.0) |
| [`CITATION.cff`](CITATION.cff) | How to cite (GitHub shows a *Cite this repository* button) |
| [`.zenodo.json`](.zenodo.json) | Metadata of the Zenodo record |

## License

- **Code:** [MIT](LICENSE).
- **Samples, text and figures:** [CC BY 4.0](LICENSE-DATA-AND-TEXT.md).

Both allow use, adaptation and redistribution, **as long as the authors are credited**. The Whittaker-Eilers function by M. H. V. Werts keeps its original license (CeCILL-B).

## How to cite

Please cite the Zenodo record:

> Bendini, H. N., & Körting, T. S. (2026). *Time Series Phenology Lab: from data cube to map with the Brazil Data Cube (notebook and reference samples, Teles Pires, Mato Grosso, 2019)*. Version 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

The DOI above always resolves to the latest version. Each release also has its own DOI, shown on the Zenodo page.

## Use of artificial intelligence

This notebook was reviewed, commented and integrated **with the assistance of generative AI**: Claude Opus 5.5, by Anthropic, used through the Claude app in November and December 2026. The authors defined the objectives, methods and content, reviewed the results and are responsible for the material. The AI is not an author.

**What was done with AI assistance**
- The download, smoothing and classification exercises were combined into a single workflow, with simplified, sequential code commented line by line.
- The polar metrics were implemented with the angle given by the date and an exact clip per quadrant.
- The season detection rule defined by the author was implemented.
- Spatial validation, the map and the area per class were added.
- The material was translated into English.

**How it was checked**
- The notebook ran end to end, without errors, on **synthetic data** with a simulated STAC catalog. The development environment had no access to the BDC.
- The polar areas were checked against an independent analytical calculation (differences around 1e-16).
- **The authors must run the notebook with the real data before each release.**

The references listed in the notebook were compiled with AI assistance; please check volumes and pages before reusing them.

## Authors

- **Hugo do Nascimento Bendini**, São Paulo State University (UNESP), [ORCID 0000-0003-4435-7610](https://orcid.org/0000-0003-4435-7610), hnbendini@gmail.com
- **Thales Sehn Körting**, National Institute for Space Research (INPE), [ORCID 0000-0002-0876-0501](https://orcid.org/0000-0002-0876-0501)
