# Customer Segmentation using GMM & EM

Machine Learning Group Project  
Hochschule Bonn-Rhein-Sieg – Winter Semester 2026/27

## Project Overview

This project focuses on Customer Segmentation using Gaussian Mixture Models (GMM) and the Expectation-Maximization (EM) algorithm.

We will explore customer datasets, perform feature engineering, train different GMM models, and compare the resulting customer segments.

## Team Members

- Abdelali El Amine
- Md Azim Khan
- Stelli Stelli

## Technologies

- Python
- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

---

# Getting Started

Follow these steps to set up the project locally.

## 1. Prerequisites

Make sure the following software is installed:

- Python: https://www.python.org/downloads/
- Git: https://git-scm.com/downloads
- Visual Studio Code: https://code.visualstudio.com/

### Required VS Code Extensions

Install these extensions in VS Code:

1. Python (Microsoft)
2. Jupyter (Microsoft)

Open VS Code, press `Ctrl + Shift + X`, search for the extensions, and install them.

## 2. Clone the Repository

Open VS Code and press:

`Ctrl + Shift + P`

Search for:

`Git: Clone`

Paste the repository URL:

```bash
git clone https://github.com/YOUR-USERNAME/customer-segmentation-gmm.git
```

Open the cloned project folder in VS Code.

Alternatively, clone it directly from Git Bash:

```bash
git clone https://github.com/YOUR-USERNAME/customer-segmentation-gmm.git
cd customer-segmentation-gmm
```

## 3. Create a Virtual Environment

Open a terminal in VS Code.

For Windows using Git Bash:

```bash
python -m venv .venv
```

This creates a local `.venv` folder containing the Python environment.

Each team member should create their own virtual environment.

## 4. Activate the Virtual Environment

Windows – Git Bash:

```bash
source .venv/Scripts/activate
```

Windows – PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Once activated, the terminal should display:

```text
(.venv)
```

## 5. Install Project Dependencies

Run:

```bash
python -m pip install -r requirements.txt
```

This installs all required Python packages.

## 6. Verify Installation

Run the following command in Git Bash:

```bash
python -c 'import numpy, pandas, sklearn, matplotlib, seaborn, ipykernel; print("Setup successful!")'
```

Expected output:

```text
Setup successful!
```

## 7. Configure Python in VS Code

1. Open the project folder in VS Code.
2. Press `Ctrl + Shift + P`.
3. Search for `Python: Select Interpreter`.
4. Select the Python interpreter inside `.venv`.

## 8. Using Jupyter Notebooks

To create a notebook:

1. Create a new file with the `.ipynb` extension.
2. Open it in VS Code.
3. Click `Select Kernel` in the top-right corner.
4. Select the Python environment `.venv`.
5. Add a Python code cell.
6. Execute the cell using `Shift + Enter`.

Example:

```python
import pandas as pd
import numpy as np
from sklearn.mixture import GaussianMixture

print("Jupyter is working!")
```

If the cell runs successfully, the environment is ready.

---

# Collaboration Guidelines

To keep our work organized:

1. Pull the latest changes before starting work.
2. Create a separate branch for each task or experiment.
3. Avoid editing the same notebook simultaneously.
4. Use clear and descriptive commit messages.
5. Push your branch to GitHub.
6. Create a Pull Request before merging changes into `main`.

Example:

```bash
git switch main
git pull
git switch -c feature/my-experiment
```

After completing your work:

```bash
git add .
git commit -m "Add GMM experiment"
git push -u origin feature/my-experiment
```

Then create a Pull Request on GitHub.

## Important Notes

- Do not commit the `.venv` folder.
- Do not commit passwords or API keys.
- Use the shared `requirements.txt` file for dependencies.
- Keep experimental work in separate branches.
- Document important design decisions and results.
- Do not commit datasets until their usage and redistribution permissions have been checked.

## Project Status

Project environment setup completed.

Dataset exploration, feature engineering, GMM experiments, and evaluation will be added progressively.

## Target Completion Date

December 25, 2026.
