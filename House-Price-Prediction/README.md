# House Price Prediction

A machine learning project that explores a housing dataset and predicts house prices using a **Random Forest Regressor** built with Python and scikit-learn.

## Project overview

This project demonstrates a basic end-to-end regression workflow:
- Data loading and inspection
- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Categorical feature encoding
- Train/test splitting
- Random Forest model training
- Model evaluation and sample prediction

## Dataset

The notebook expects a CSV file named `housePrice.csv` inside the `data/` directory.

Expected columns:

| Column | Description |
|---|---|
| `Area` | Property area |
| `Room` | Number of rooms |
| `Parking` | Parking availability |
| `Warehouse` | Warehouse availability |
| `Elevator` | Elevator availability |
| `Address` | Property location |
| `Price` | Target variable used for prediction |
| `Price(USD)` | USD price column present in the dataset |

**Dataset source:** Add the original dataset source URL and attribution here before publishing. The dataset itself is not included in this repository yet. Check its license/terms before uploading or redistributing it.

## Methodology

1. Convert `Area` to a numeric feature.
2. Remove rows with missing addresses or invalid/missing area values.
3. Exclude areas outside the selected range `(0, 1000)`.
4. One-hot encode `Address` using `OneHotEncoder(handle_unknown="ignore")`.
5. Pass the remaining features through the preprocessing pipeline.
6. Split the data into training and testing sets (80/20, `random_state=42`).
7. Train a `RandomForestRegressor` with 300 trees.

### Features

- Area
- Room
- Parking
- Warehouse
- Elevator
- Address

### Target

- `Price`

## Results

The notebook currently reports the following results on its test split:

| Metric | Result |
|---|---:|
| MAE | 1,448,755,029.76 |
| MSE | 1.4049 × 10¹⁹ |
| RMSE | 3,748,219,953.34 |
| R² | 0.8143 |

The R² score indicates that the model explains approximately 81.43% of the variance in the test-set target values for this particular split. MAE/RMSE are expressed in the same unit as the `Price` column. Confirm and document that unit from the dataset source.

These are the results recorded in the supplied notebook; they may change if the dataset or environment changes. They should not be interpreted as evidence of clinical or financial reliability.

## Sample prediction

The notebook includes an example prediction for a 100-area, 2-room property with parking, warehouse, and elevator in Niavaran. The model's output is printed in the notebook.

## Repository structure

```text
House-Price-Prediction/
├── data/
│   └── .gitkeep
├── notebooks/
│   └── house_price_prediction.ipynb
├── results/
│   └── .gitkeep
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/NIMIRZAEI/House-Price-Prediction.git
cd House-Price-Prediction
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Place `housePrice.csv` in the `data/` directory, then launch Jupyter:

```bash
jupyter notebook
```

Open `notebooks/house_price_prediction.ipynb` and run the cells from top to bottom.

## Limitations and future improvements

- Confirm the dataset's source, license, currency, and price units.
- Investigate outliers and the effect of extreme house prices.
- Compare Random Forest with Linear Regression, Decision Tree, and Gradient Boosting.
- Use cross-validation and tune hyperparameters.
- Consider a log transformation of the target if justified by exploratory analysis.
- Evaluate generalization carefully; location categories and the dataset's sampling process can affect performance.

## Tools and libraries

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook

## Author

**NIMA MIRZAEI**

- GitHub: [@NIMIRZAEI](https://github.com/NIMIRZAEI)
- LinkedIn: (https://www.linkedin.com/in/nimirzaei/)

---

If you use or adapt this project, please cite the original dataset source and respect its license.
