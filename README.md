# Customer Segmentation with Gaussian Mixture Models

A team machine-learning project exploring customer segmentation with Gaussian Mixture Models (GMM) and the Expectation-Maximization (EM) algorithm.

**Hochschule Bonn-Rhein-Sieg | Winter Semester 2026/27**

## Project overview

This project investigates how customer spending, purchase frequency, recency, and demographic attributes shape customer segments. We compare a behaviour-only feature set with an extended feature set that also includes household income and estimated age.

The experiments use the Customer Personality Analysis dataset. The preparation notebook starts with 2,240 customer records; the GMM 4 training comparison uses 2,212 records after the documented cleaning checks.

## Team

- Abdelali El Amine
- Md Azim Khan
- Stelli Stelli

## Notebooks

| Notebook | What it covers |
|---|---|
| [Demographics and behaviour preparation](notebooks/demographics_behavior.ipynb) | Data inspection, feature engineering, missing and unusual value checks, feature distributions, transformations, and export of the cleaned feature table. |
| [GMM 4 training and comparison](notebooks/gmm4_training.ipynb) | GMM fitting, component and covariance comparisons, cluster assignment comparison, ARI analysis, cluster profiles, and random-seed sensitivity checks. |

## Dataset and features

Source dataset: [Customer Personality Analysis on Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis). The Kaggle dataset page labels the source data **CC0: Public Domain** (checked 1 January 2027). Retain attribution to the dataset creator and source when reusing the data.

The analysis derives five features:

- **TotalSpending**: sum of the six product-category spending columns.
- **TotalPurchases**: web, catalog, and store purchases combined.
- **Recency**: days since the customer's last purchase.
- **Income**: annual household income.
- **Age**: estimated as 2014 minus birth year, using the latest observed enrollment year in this dataset. This is a historical approximation, not an exact age.

The preparation notebook reports 2,240 rows and 29 columns in the source dataset. It flags 24 records with missing feature values, 3 records with estimated age above 110, and 1 record with the isolated income value 666,666. The union of these flags contains 28 records, which are set aside for review; 2,212 records remain. The inspected modelling columns contain no negative values. There are no duplicate IDs or exact duplicate rows, although 182 profiles repeat when the ID column is ignored.

## Method

1. Inspect source data quality and construct the five analysis features.
2. Use 2014 as the age reference year, flag missing and unusual values, and retain the 2,212 unflagged customer records.
3. Apply `log1p` to total spending and standardize the modelling features.
4. Build a behaviour-only input (spending, purchases, and recency) and an extended input (the same three features plus income and age).
5. Fit Gaussian Mixture Models with full and diagonal covariance, testing 2 to 6 components with five initializations.
6. Compare customer assignments using Adjusted Rand Index (ARI), inspect cross-tabulations, and summarize cluster profiles in their original feature units.
7. Repeat separate income and age comparisons across multiple random seeds to assess sensitivity.

## Recorded experiment results

The values below are taken from the saved outputs in `gmm4_training.ipynb`. They have not been independently rerun for this README.

| Feature set | Lowest recorded BIC | Components | Covariance |
|---|---:|---:|---|
| Behaviour only | 10,870.92 | 6 | Full |
| Demographics + behaviour | 20,669.70 | 5 | Full |

All 20 fits in the recorded component-count and covariance sweep converged. The BIC values are calculated on feature spaces with different dimensionality, so they should not be treated as a direct head-to-head score.

For the selected six-component behaviour model and five-component demographic model, the recorded assignment agreement was **ARI 0.485**. When both models used five components, the recorded ARI was **0.490**.

In the separate-feature seed experiment:

- With five components, age changed assignments more often in 6 of 10 runs. Mean ARI was 0.692 for age and 0.789 for income.
- With six components, age changed assignments more often in 7 of 10 runs. Mean ARI was 0.688 for age and 0.691 for income.

The effect depends on the number of mixture components and the random seed. These results describe this dataset and experiment; they do not establish that age is generally more influential than income.

## Visual results

### Feature distributions

The preparation notebook includes histograms for the five cleaned features. The recorded skewness of total spending changes from 0.86 before the log transformation to -0.38 after `log1p`.

![Distributions of the five cleaned customer features](docs/images/gmm4-feature-distributions.png)

### Demographic-model clusters

The training notebook plots estimated age against annual household income, with customers coloured by the five demographic-model clusters. The model also uses spending, purchase frequency, and recency, so overlap in this two-dimensional view is expected.

![Five GMM demographic clusters by estimated age and annual household income](docs/images/gmm4-demographic-clusters.png)

## Setup

### Requirements

- Python 3.12 (the saved notebook kernel metadata records Python 3.12.14)
- Git
- Jupyter Notebook or Visual Studio Code with the Python and Jupyter extensions

### Clone the repository

```bash
git clone https://github.com/Tonmoy60/customer-segmentation-gmm.git
cd customer-segmentation-gmm
```

### Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

Open the notebooks and run cells from top to bottom. They expect the project data files under `data/`. Check the dataset source and project instructions before downloading or redistributing data.

## Technologies

Python | pandas | NumPy | scikit-learn | Matplotlib | Seaborn | Jupyter

## Collaboration

This is a team project. Keep experimental changes in separate branches, pull the latest changes before starting work, and use pull requests to propose changes to the shared branch. Preserve contributor attribution and document material changes to experiments and results.

## Notes and limitations

- The estimated age is derived from the latest enrollment year and birth year; it is not an exact age measurement.
- The 110-year age threshold and the isolated income-value exclusion are working data-cleaning decisions, not ground truth.
- GMM results can depend on initialization, component count, feature scaling, and feature selection.
- BIC comparisons across feature sets with different dimensionality are not direct evidence that one feature set is better.
- Recorded notebook outputs are historical results and may differ when rerun with different library versions or settings.
