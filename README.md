# Insurance Charges Data Analysis

A data analysis and machine learning project exploring the factors that drive medical insurance costs in the US.

## Dataset

The dataset contains **1,338 records** of medical insurance policyholders with the following features:

| Feature | Description |
|---------|-------------|
| `age` | Age of the policyholder |
| `sex` | Gender (male / female) |
| `bmi` | Body Mass Index |
| `children` | Number of dependants covered |
| `smoker` | Smoking status (yes / no) |
| `region` | US residential region |
| `charges` | Individual medical costs billed by insurance |

## Key Findings

1. **Smoking is the strongest driver** — smokers pay ~3.8x more than non-smokers
2. **Age correlates positively** with charges
3. **BMI matters most for smokers** — obese smokers form a distinct high-cost cluster (>$30K)
4. **Region and sex** have minimal impact on charges
5. **Random Forest model achieves R² = 0.87** vs Linear Regression at 0.78

## Project Structure

```
├── data/
│   └── insurance.csv          # Source dataset
├── notebooks/
│   └── insurance_analysis.ipynb   # Full analysis notebook
├── images/                    # Generated visualisations
├── requirements.txt
└── README.md
```

## Analysis Steps

1. **Data Loading & Quality Check** — missing values, duplicates, data types
2. **Univariate Analysis** — distribution of each feature
3. **Bivariate Analysis** — relationships between features and charges
4. **Correlation Analysis** — heatmap of feature correlations
5. **Feature Engineering** — age groups, BMI categories, interaction features
6. **Predictive Modelling** — Linear Regression vs Random Forest
7. **Feature Importance** — identifying key cost drivers

## Model Performance

| Model | R² Score | MAE |
|-------|----------|-----|
| Linear Regression | 0.78 | $4,181 |
| Random Forest | 0.87 | $2,550 |

## Setup & Usage

```bash
# Clone the repository
git clone https://github.com/SankariMetworworx/insurance-data-analysis.git
cd insurance-data-analysis

# Install dependencies
pip install -r requirements.txt

# Open the notebook
jupyter notebook notebooks/insurance_analysis.ipynb
```

## Technologies Used

- Python 3.x
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

## License

This project is for educational purposes.
