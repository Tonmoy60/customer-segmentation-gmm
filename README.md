# Customer Segmentation with Gaussian Mixture Models

A team machine-learning project exploring customer segmentation using **Gaussian Mixture Models (GMM)** and the **Expectation-Maximization (EM)** algorithm.

**Course:** Machine Learning Group Project  
**Institution:** Hochschule Bonn-Rhein-Sieg  
**Semester:** Winter Semester 2026/27

## Project overview

The goal of this project is to investigate how customers can be grouped based on relevant features in a customer dataset. The planned workflow includes data exploration, preprocessing and feature engineering, fitting Gaussian Mixture Models, and comparing the resulting segments.

Gaussian Mixture Models provide a probabilistic clustering approach: rather than assigning each observation only to a single hard cluster, a fitted model can estimate the probability that an observation belongs to each component.

This repository is a collaborative project. The README documents the project setup and intended workflow; model experiments and results should be added here as the team completes and verifies them.

## Team

- Abdelali El Amine
- Md Azim Khan
- Stelli Stelli

## Technology stack

- **Language:** Python
- **Data handling:** NumPy, pandas
- **Machine learning:** scikit-learn
- **Visualisation:** Matplotlib, Seaborn
- **Development:** Jupyter Notebook, Visual Studio Code
- **Collaboration:** Git and GitHub

The dependencies are listed in [requirements.txt](requirements.txt).

## Repository contents

| Path | Purpose |
|---|---|
| `README.md` | Project overview and setup instructions |
| `requirements.txt` | Python package dependencies |
| `.gitignore` | Excludes local environments, caches and local data |
| `test.ipynb` | Initial Jupyter environment smoke test |

**Current note:** `test.ipynb` currently checks that Jupyter and the required imports work. It is not yet a documented GMM experiment notebook.

## Getting started

### 1. Prerequisites

Install:

- Python
- Git
- Visual Studio Code (optional)
- The Python and Jupyter extensions for Visual Studio Code (optional)

### 2. Clone the repository

```bash
git clone https://github.com/Tonmoy60/customer-segmentation-gmm.git
cd customer-segmentation-gmm
```

### 3. Create a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (Git Bash):**

```bash
python -m venv .venv
source .venv/Scripts/activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Verify the environment

```bash
python -c "import numpy, pandas, sklearn, matplotlib, seaborn, ipykernel; print('Environment setup successful.')"
```

### 6. Open the notebook

Start Jupyter:

```bash
jupyter notebook
```

Alternatively, open the repository in Visual Studio Code, open `test.ipynb`, and select the Python interpreter from the `.venv` environment.

## Planned machine-learning workflow

The project aims to document the following stages as experiments are implemented:

1. **Dataset understanding:** Describe the dataset, its source, features and target use.
2. **Exploratory data analysis:** Inspect distributions, relationships, missing values and potential outliers.
3. **Preprocessing:** Document transformations and feature scaling, including the reasoning behind each choice.
4. **Model fitting:** Train Gaussian Mixture Models with documented configurations.
5. **Model selection:** Compare candidate component counts and explain the selection criteria used.
6. **Cluster interpretation:** Profile the resulting segments and visualise meaningful differences.
7. **Evaluation:** Report appropriate metrics and limitations, supported by reproducible outputs.

No model performance figures or final cluster interpretations are reported here until they have been produced and verified by the team.

## Dataset and data handling

Document the dataset name, original source, licence or usage conditions, selected features, and preprocessing decisions when the team finalises the experiment.

The current `.gitignore` excludes the local `data/` directory. Keep local or restricted datasets out of Git unless the team has confirmed that redistribution is permitted. Provide clear download instructions or a small permitted sample when appropriate.

## Collaboration

To keep team contributions organised:

1. Pull the latest changes before starting work.
2. Create a branch for each task or experiment.
3. Avoid editing the same notebook simultaneously.
4. Use descriptive commit messages.
5. Push your branch and open a Pull Request for review.

Example:

```bash
git switch main
git pull
git switch -c feature/eda
```

After making and testing changes:

```bash
git add .
git commit -m "Add exploratory data analysis"
git push -u origin feature/eda
```

Then open a Pull Request on GitHub.

### Good repository practices

- Do not commit the `.venv/` directory.
- Do not commit passwords, tokens or other secrets.
- Keep dependencies documented in `requirements.txt`.
- Clear unnecessary notebook outputs before committing.
- Record random seeds and model configurations where relevant.
- Explain important experimental decisions and limitations.

## Project status

**Environment setup:** The repository includes dependency instructions and an initial Jupyter smoke-test notebook.

**Next documentation and implementation milestones:** dataset description, exploratory analysis, preprocessing, GMM experiments, model comparison, and interpretation of customer segments.

The status of each milestone should be updated as the team completes and reviews the corresponding work.

## Acknowledgements

This is a collaborative course project at Hochschule Bonn-Rhein-Sieg.