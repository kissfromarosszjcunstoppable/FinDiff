# FinDiff for Financial Tabular Data

A Spring 2025 Columbia University course project with the European Investment Bank. We reproduced FinDiff and benchmarked it against CTGAN, TVAE, and TabDDPM on UCI credit card default data and Philadelphia city payments data.

The notebooks prepare each dataset, train a model, sample synthetic records, and evaluate the resulting tables. The experiments examine fidelity, predictive utility, distance to real records, and the novelty of generated records. The city payments variants explore vendor-level and sector-level representations.

## Experiment notebooks

| Model | Credit card default | Philadelphia city payments |
| --- | --- | --- |
| FinDiff | [Credit default](FinDiff/FinDiff_Credit_Default.ipynb) | [Payments](FinDiff/FinDiff_Phily.ipynb), [sector](FinDiff/FinDiff_Phily_Sector.ipynb) |
| CTGAN | [Credit default](CTGAN/CTGAN_Credit_Default.ipynb) | [Payments](CTGAN/CTGAN_Philly.ipynb), [sector](CTGAN/CTGAN-Philly-sector.ipynb) |
| TVAE | [Credit default](TVAE/TVAE_Credit_Default.ipynb) | [Payments](TVAE/TVAE_philly.ipynb), [sector](TVAE/TVAE-philly-sector.ipynb) |
| TabDDPM | [Credit default](TabDDPM/TabDDPM_credit.ipynb) | [With vendor](TabDDPM/TabDDPM_CityPayments_with_vendor.ipynb), [without vendor](TabDDPM/TabDDPM_CityPayments_without_vendor.ipynb), [sector](TabDDPM/TabDDPM_CityPayments_sector.ipynb) |

Archived model files are in [`FinDiff_Models/`](FinDiff_Models/), [`CTGAN_Models/`](CTGAN_Models/), and [`TVAE_Models/`](TVAE_Models/).

## Run an experiment

Open the notebook for the dataset and model you want to examine. Follow that notebook's setup cells, supply the matching dataset, and update the local or Colab file paths and device settings before training. Model dependencies differ across notebooks. For TabDDPM, see the [baseline environment and pipeline instructions](third_party/tab-ddpm/README.md).

## TabDDPM source

[`third_party/tab-ddpm/`](third_party/tab-ddpm/) contains the project’s frozen [fork snapshot](https://github.com/kissfromarosszjcunstoppable/tab-ddpm/tree/b476257dd460b778ba09eb97f7a51d6490fa17f8) with its model implementation, baseline code, configurations, and license files. The [upstream project](https://github.com/yandex-research/tab-ddpm) accompanies *TabDDPM: Modelling Tabular Data with Diffusion Models*. See the bundled [MIT license](third_party/tab-ddpm/LICENSE.md).
