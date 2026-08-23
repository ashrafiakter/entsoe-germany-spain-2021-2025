# ENTSO-E Germany–Spain Hourly Electricity Market Dataset (2021–2025)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22070470.svg)](https://doi.org/10.5281/zenodo.22070470)

## Overview

This repository contains the cleaned, analysis-ready hourly dataset used in:

> Akter, A., Yousuf, K.B., Tanmoy, S.N., Noor, H.A., Ahmed, A. *Renewable Energy Penetration, Merit-Order Price Suppression, and Flexibility Stress in European Electricity Markets: A Five-Year Integrated Econometric and Machine Learning Analysis of Germany and Spain.* (submitted to *Applied Energy*).

The dataset combines hourly load, solar generation, wind generation, and day-ahead electricity price data for **Germany (DE)** and **Spain (ES)** from **2021 to 2025**, sourced and harmonised from the [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/).

## Contents

```
entsoe_clean.csv       # the dataset (87,648 rows × 8 columns)
DATA_DICTIONARY.md     # column-by-column description and validation notes
LICENSE                # CC BY 4.0
CITATION.cff           # machine-readable citation metadata
```

## Quick start

```python
import pandas as pd
df = pd.read_csv("entsoe_clean.csv", parse_dates=["timestamp"])
df.head()
```

See `DATA_DICTIONARY.md` for full column definitions, units, and data-quality notes.

## Source data

Raw hourly load, generation, and day-ahead price series were retrieved from the ENTSO-E Transparency Platform. This repository provides the cleaned and merged version (feature-engineered `net_load_mw` column added) used directly in the analysis; it does not redistribute ENTSO-E's raw platform exports.

## License

The dataset in this repository is released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See `LICENSE` for details.

## How to cite

If you use this dataset, please cite both the dataset (via its Zenodo DOI, see badge above) and the associated paper. See `CITATION.cff` for machine-readable metadata, or use the citation snippet Zenodo generates for the archived release.

## Contact

For questions about the dataset, please open an issue on this repository or contact the corresponding author listed in the associated paper.
