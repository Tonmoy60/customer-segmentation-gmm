# Customer Segmentation with Gaussian Mixture Models

A team machine-learning project exploring customer segmentation with Gaussian Mixture Models (GMM) and the Expectation-Maximization algorithm.

**Hochschule Bonn-Rhein-Sieg · Winter Semester 2026/27**

## Project overview

This project investigates how customer spending, purchase frequency, recency, and demographic attributes shape customer segments. We compare a behaviour-only feature set with an extended feature set that also includes household income and estimated age.

The experiments use the Customer Personality Analysis dataset and work with 2,240 original customer records. The GMM training comparison uses 2,212 customers after demographic-feature preparation.

## Team

- Abdelali El Amine
- Md Azim Khan
- Stelli Stelli

## Notebooks

| Notebook | Purpose |
|---|---|
| [Demographics & behaviour preparation](notebooks/demographics_behavior.ipynb) | Load and inspect the source data, construct five features, review missing/unusual values, and prepare demographic and behaviour features. |
| [GMM 4 training and comparison](notebooks/gmm4_training.ipynb) | Fit behaviour-only and demographics-augmented GMMs, compare component counts and covariance types, measure assignment changes, and inspect cluster profiles. |

## Dataset and features

Source: [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).

The feature preparation notebook derives:

- **TotalSpending** — sum of the six product-category spending columns.
- **TotalPurchases** — combined web, catalog, and store purchases.
- **Recency** — days since the customer's last purchase.
- **Income** — annual household income.
- **Age** — estimated from the latest observed enrollment year minus birth year. This is a historical approximation, not a directly observed age.

The preparation notebook reports 2,240 rows and 29 source columns. It identifies 24 missing income values, no negative values in the inspected modelling columns, no duplicate IDs, and 182 repeated customer profiles when the ID column is ignored. The training comparison uses 2,212 prepared rows.

## Method

1. Inspect source data quality and construct the five analysis features.
2. Apply a log transform to total spending and standardize the modelling features.
3. Build a behaviour-only input (spending, purchases, recency) and an extended input (those three features plus income and age).
4. Fit Gaussian Mixture Models with full and diagonal covariance, testing 2–6 components, five initializations, and a fixed seed for the initial model-selection comparison.
5. Compare customer assignments using Adjusted Rand Index (ARI), inspect cross-tabulations, and summarize cluster profiles in original feature units.
6. Repeat the separate income/age comparisons across multiple random seeds to assess sensitivity.

## Recorded experiment results

The following values are taken from the saved outputs in `gmm4_training.ipynb`; they have not been independently rerun for this README.

| Feature set | Lowest recorded BIC | Components | Covariance |
|---|---:|---:|---|
| Behaviour only | 10,870.92 | 6 | Full |
| Demographics + behaviour | 20,669.70 | 5 | Full |

All 20 fits in the recorded component-count/covariance sweep converged. These BIC values come from different feature spaces and should not be read as a direct head-to-head score.

For the selected six-component behaviour model and five-component demographic model, the recorded assignment agreement was **ARI 0.485**. When both models used five components, the recorded ARI was **0.490**.

In the separate-feature seed experiment:

- With five components, age changed assignments more often (6 of 10 seeds); mean ARI was 0.692 for age and 0.789 for income.
- With six components, age changed assignments more often (7 of 10 seeds); mean ARI was 0.688 for age and 0.691 for income.

The effect is sensitive to the number of mixture components and random seed. These results describe this dataset and experiment; they do not establish that age is generally more influential than income.

## Visual analysis

The training notebook includes a scatter plot of estimated age against annual household income, with points coloured by the five demographic-model clusters. Because the model also uses spending, purchase frequency, and recency, overlap in this two-dimensional view is expected and does not by itself imply poor clustering.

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

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

Open the notebooks and run cells from top to bottom. The notebooks expect the project data files under `data/`; check the dataset source and project instructions before downloading or redistributing any data.

## Technologies

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter

## Collaboration

This is a team project. Please keep experimental changes in separate branches, pull the latest changes before starting work, and use pull requests to propose changes to the shared branch. Preserve contributor attribution and document material changes to experiments and results.

## Notes and limitations

- The estimated age is derived from the latest enrollment year and birth year; it is not an exact age measurement.
- Income has missing values in the raw data; consult the preparation notebook for the handling and exclusion logic.
- GMM results can depend on initialization, component count, feature scaling, and feature selection.
- BIC comparisons across feature sets with different dimensionality are not direct evidence that one feature set is better.
- Recorded notebook outputs are historical results and may differ when rerun with different library versions or settings.
