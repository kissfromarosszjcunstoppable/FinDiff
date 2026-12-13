# FinDiff for Financial Tabular Data

A Spring 2025 Columbia University AI in Finance team project with the European Investment Bank. We reproduced FinDiff and benchmarked it against CTGAN, TVAE, and TabDDPM on UCI credit card default data and Philadelphia city payments data.

Each notebook preprocesses its dataset, trains a generator, samples synthetic records, and evaluates column and pairwise fidelity, downstream utility, distance to real records, and row novelty.

## Experiment notebooks

| Model | Credit card default | Philadelphia city payments |
| --- | --- | --- |
| FinDiff | [Ordinal encoding](FinDiff/FinDiff_Credit_Default.ipynb), [original encoding](FinDiff/FinDiff_credit_default_author.ipynb) | [Payments](FinDiff/FinDiff_Phily.ipynb), [sector](FinDiff/FinDiff_Phily_Sector.ipynb) |
| CTGAN | [Credit default](CTGAN/CTGAN_Credit_Default.ipynb) | [Payments](CTGAN/CTGAN_Philly.ipynb), [sector](CTGAN/CTGAN-Philly-sector.ipynb) |
| TVAE | [Credit default](TVAE/TVAE_Credit_Default.ipynb) | [Payments](TVAE/TVAE_philly.ipynb), [sector](TVAE/TVAE-philly-sector.ipynb) |
| TabDDPM | [Credit default](TabDDPM/TabDDPM_credit.ipynb) | [With vendor](TabDDPM/TabDDPM_CityPayments_with_vendor.ipynb), [without vendor](TabDDPM/TabDDPM_CityPayments_without_vendor.ipynb), [sector](TabDDPM/TabDDPM_CityPayments_sector.ipynb) |

Archived model files are in [`FinDiff_Models/`](FinDiff_Models/), [`CTGAN_Models/`](CTGAN_Models/), and [`TVAE_Models/`](TVAE_Models/).

## Results from the project report

- **Credit card default.** Treating ordinal categories as numerical features increased FinDiff’s pairwise fidelity score from 0.7800 to 0.8827. Downstream utility decreased from 0.9927 to 0.9667.
- **Philadelphia city payments.** Replacing vendor names with sector labels increased FinDiff’s reported downstream utility from 0.0637 to 0.7169.

## Run an experiment

Open a notebook from the table and follow its setup cells. Supply the matching input data and update any local or Colab paths and device settings. The sector notebooks require a prepared `city_payments_sector_label_fy2017.csv`. The FinDiff notebooks use PyTorch, and the CTGAN and TVAE notebooks use SDV. For TabDDPM, see the [baseline environment and pipeline instructions](third_party/tab-ddpm/README.md).

## TabDDPM source

[`third_party/tab-ddpm/`](third_party/tab-ddpm/) contains the project’s frozen [fork snapshot](https://github.com/kissfromarosszjcunstoppable/tab-ddpm/tree/b476257dd460b778ba09eb97f7a51d6490fa17f8) with its model implementation, baseline code, configurations, and license files. The [upstream project](https://github.com/yandex-research/tab-ddpm) accompanies *TabDDPM: Modelling Tabular Data with Diffusion Models*. See the bundled [MIT license](third_party/tab-ddpm/LICENSE.md).
