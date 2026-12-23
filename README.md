# California Housing Valuation & Market Drivers — Data Science Capstone

**Author:** Adarsh Nandiwadekar

An end-to-end data science capstone project predicting residential median house values across 20,640 California census block groups. The project combines exploratory data analysis, geospatial analysis, feature engineering, multi-model benchmarking, residual diagnostics, and actionable real-estate recommendations.

## Project Structure

```text
capstone-project-adarsh/
├── data/
│   └── california_housing.csv
├── notebooks/
│   └── capstone_california_housing_valuation.ipynb
├── presentation/
│   └── Capstone_Presentation.md
├── reports/
│   ├── Final_Capstone_Project_Report.docx
│   └── figures/
│       ├── cap_fig_1.png
│       ├── cap_fig_2.png
│       └── cap_fig_3.png
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── .gitignore
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.11 or newer
- `pip`
- JupyterLab (installed from `requirements.txt`)

## Local Setup

### macOS/Linux

```bash
git clone https://github.com/adarshnandiwadekar/capstone-project-adarsh.git
cd capstone-project-adarsh

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Windows PowerShell

```powershell
git clone https://github.com/adarshnandiwadekar/capstone-project-adarsh.git
cd capstone-project-adarsh

py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the Notebook

Start JupyterLab from the repository root:

```bash
jupyter lab
```

Open `notebooks/capstone_california_housing_valuation.ipynb` and run the cells from top to bottom. The notebook reads the dataset from `data/california_housing.csv` and uses the figures in `reports/figures/` for the project outputs.

## Reports and Presentation

- The written report is available at `reports/Final_Capstone_Project_Report.docx`.
- The presentation source is available at `presentation/Capstone_Presentation.md`.
- Supporting visualizations are stored in `reports/figures/`.

## Validate Locally

The same lightweight checks used by GitHub Actions can be run locally:

```bash
python - <<'PY'
import ast
import json
from pathlib import Path

notebook = Path("notebooks/capstone_california_housing_valuation.ipynb")
content = json.loads(notebook.read_text(encoding="utf-8"))

for cell in content["cells"]:
    if cell.get("cell_type") == "code":
        ast.parse("".join(cell.get("source", [])))

assert Path("data/california_housing.csv").exists()
print("Project validation passed")
PY
```

## GitHub Actions CI/CD

The workflow in `.github/workflows/ci-cd.yml`:

1. Runs on pushes to `main` and on pull requests.
2. Installs the project dependencies on Python 3.11.
3. Validates the notebook JSON, Python syntax in code cells, required dataset, and required project files.
4. On a successful push to `main`, packages the project and publishes a downloadable ZIP artifact named `california-housing-capstone-<commit-sha>`.

The workflow does not require repository secrets and does not publish data outside GitHub Actions artifacts.
