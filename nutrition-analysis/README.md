# McDonald's Nutrition Analysis (EDA)

A beginner-friendly exploratory data analysis project using a public historical McDonald's nutrition dataset. The notebook loads and inspects the data, cleans column names and data types, compares menu categories, creates visualizations, and exports a cleaned CSV.

> **Dataset caveat:** This is a historical dataset, not a current menu. Nutrition values describe the dataset's listed serving sizes and are not medical or personalized dietary advice.

## Project contents

```text
nutrition-analysis/
├── data/
│   └── .gitkeep                                # CSV files are downloaded locally
├── notebooks/
│   └── nutrition_analysis.ipynb                # Complete EDA
├── README.md
├── requirements.txt
└── .venv/                                       # Local virtual environment; do not share
```

The notebook creates `data/mcdonalds_nutrition_cleaned.csv` when its export cell runs. CSV files and `.venv` are excluded from Git: the dataset's redistribution license is listed as unknown, and the virtual environment is specific to each computer.

## Dataset source

- Original dataset page: [Kaggle — Nutrition Facts for McDonald's Menu](https://www.kaggle.com/datasets/mcdonalds/nutrition-facts)
- The CSV was downloaded from a [public GitHub mirror](https://github.com/Enjia/Nutrition-Facts-for-McDonald-s-Menu), whose README attributes the dataset to Kaggle.
- Kaggle describes the nutrition facts as scraped from the McDonald's website. Its dataset page lists the license as unknown; check the source terms before redistributing the data.

To run the notebook, download the dataset from the Kaggle page above, place its `menu.csv` file in the project's `data` folder, and rename it `mcdonalds_nutrition.csv`. The original dataset used for this analysis contains 260 menu items and 24 columns. Each person should check Kaggle's current terms before downloading or sharing the data.

## What the notebook explores

- Dataset dimensions, columns, data types, descriptive statistics, missing values, and duplicates
- Cleaning column names and ensuring nutrition measurements are numeric
- Average calories and category-level nutrition averages
- The ten items with the most calories, protein, and total fat
- Histograms and box plots for calories, fat, carbohydrates, protein, and sodium
- Category comparison charts, nutrient scatter plots, and a correlation heatmap
- A cleaned CSV export and findings calculated directly from the data

The notebook's exploratory “lower calories, higher protein” shortlist is based on dataset medians. It is an analysis filter, not a definition of healthy food.

## Setup on Windows

### 1. Install Python and VS Code extensions

Install Python 3.12 or later. In VS Code, install Microsoft's **Python** and **Jupyter** extensions.

### 2. Open the project folder

In VS Code, choose **File → Open Folder** and open the `nutrition-analysis` folder.

### 3. Create and activate a virtual environment

Open a PowerShell terminal in the project folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell says that `python` is not recognized, restart VS Code after installing Python or use **Python: Create Environment** from the Command Palette and choose Python 3.12. The virtual environment keeps this project's libraries separate from other projects.

### 4. Select the interpreter and run the notebook

1. Open the Command Palette with **Ctrl+Shift+P**.
2. Choose **Python: Select Interpreter** and select the interpreter inside `.venv`.
3. Open `notebooks/nutrition_analysis.ipynb`.
4. If prompted, select the `.venv` Python environment as the notebook kernel.
5. Choose **Run All** to execute the notebook from top to bottom.

The notebook searches common working-directory locations for `data/mcdonalds_nutrition.csv`. Its final export cell writes `data/mcdonalds_nutrition_cleaned.csv` and replaces that generated file on subsequent runs.

## Dependencies

The required packages are listed in [requirements.txt](requirements.txt): Pandas, NumPy, Matplotlib, Seaborn, Jupyter, and ipykernel.
