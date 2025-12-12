# M&A InsightPro

A predictive analytics solution for Merger & Acquisition (M&A) deal outcome prediction, designed to support event-driven investment strategies for hedge funds and institutional investors.

## Project Overview

M&A InsightPro is a machine learning classification system that predicts the success or failure of announced M&A transactions. By analyzing historical deal characteristics, company financials, and market factors, the model generates actionable investment signals to identify arbitrage opportunities in the M&A market.

## Business Objective

- **Primary Goal**: Predict M&A deal outcomes (success/failure) to generate buy/short investment signals
- **Target Users**: Hedge funds and institutional investors pursuing event-driven strategies
- **Value Proposition**: Enable investors to capitalize on mispricing opportunities by comparing predicted deal success rates against current stock prices

## Data Source

- **Provider**: Capital IQ (via Cornell University subscription)
- **Scope**: USA-based M&A transactions involving publicly listed companies
- **Time Period**: Historical records through December 2022
- **Initial Records**: 4,687 transactions
- **Final Dataset**: 850 records after data cleaning and quality filtering

## Methodology

### Data Preprocessing
1. **Data Cleaning**: Removed incomplete transactions and irrelevant columns (ticker symbols, company names, transaction IDs)
2. **Missing Value Handling**: Addressed financial metrics with missing/zero values through strategic deletion
3. **Feature Engineering**: Created binary indicators for foreign buyers, same-sector deals, hostile transactions, and change of control
4. **Standardization**: Applied StandardScaler to normalize continuous features
5. **Class Balancing**: Implemented SMOTE (Synthetic Minority Over-sampling Technique) to address class imbalance
6. **Multicollinearity Check**: Used Variance Inflation Factor (VIF) analysis to identify and remove highly correlated features

### Train-Test Split
- **Training Set**: 80% (1,134 records)
- **Test Set**: 20% (284 records)

## Models Implemented

### 1. Logistic Regression
- Binary classification with regularization tuning
- Hyperparameter optimization via GridSearchCV
- Interpretable coefficients for feature impact analysis

### 2. Decision Tree Classifier
- Non-linear pattern capture with clear decision rules
- Hyperparameter tuning (depth, split criteria, min samples)
- Feature importance scoring for interpretability

## Model Performance

| Metric | Logistic Regression | Decision Tree |
|--------|---------------------|---------------|
| Accuracy | 0.8345 | 0.8979 |
| Precision | 0.8012 | 0.8986 |
| Recall | 0.9048 | 0.9048 |
| AUC | 0.9006 | 0.9450 |

## Key Features

| Feature Category | Variables |
|------------------|-----------|
| Deal Characteristics | Deal Value, Percentage Sought, Offer Price, Days to Completion |
| Deal Type Indicators | Hostile, Solicited, Foreign Buyer, Same Sector, Change of Control |
| Financial Metrics | Market Cap, Revenue, Total Assets, Net Debt, Net Income |
| Market Conditions | Interest Rate at Announcement |
| Sector Classification | Buyer Sector, Target Sector (One-Hot Encoded) |

## Technologies Used

- **Language**: Python 3.x
- **Data Processing**: pandas, numpy
- **Machine Learning**: scikit-learn, imbalanced-learn
- **Statistical Analysis**: statsmodels, scipy
- **Visualization**: matplotlib, seaborn

## Project Structure

```
M&A-InsightPro/
├── README.md
├── M&A InsightPro.ipynb      # Main analysis notebook
└── M&A InsightPro.csv        # Source dataset
```

## Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn imbalanced-learn statsmodels matplotlib seaborn scipy
```

### Running the Analysis
1. Clone the repository
2. Open `M&A InsightPro.ipynb` in Jupyter Notebook or JupyterLab
3. Execute cells sequentially to reproduce the analysis

## Course Information

**Course**: BANA 6070 - Designing Data Products (now Designing and Building AI Solutions)
**Institution**: Cornell University Johnson School of Management
**Program**: Master of Science in Business Analytics (MSBA)

## Author

**Tzu-Chieh Lin**
GitHub: [@UPennTCLin](https://github.com/UPennTCLin)

## License

This project is for educational and portfolio demonstration purposes.
