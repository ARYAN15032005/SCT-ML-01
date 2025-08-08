# House Price Prediction using Linear Regression

## 🏠 Project Overview
This project implements a **Linear Regression model** to predict house prices based on key features like square footage, bedrooms, and bathrooms. Developed as part of my machine learning internship.

## 📊 Dataset
- **Source**: [Kaggle House Prices Dataset](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data) (or specify your source)
- **Features Used**:
  - `GrLivArea`: Above grade living area (sq ft)
  - `BedroomAbvGr`: Number of bedrooms
  - `FullBath` + `HalfBath`: Combined into `TotalBathrooms`

## 🛠️ Implementation Steps
1. **Data Preprocessing**:
   - Handled missing values
   - Feature engineering (`TotalBathrooms = FullBath + 0.5*HalfBath`)
2. **Model Training**:
   - Scikit-learn's `LinearRegression`
   - Evaluated using Mean Absolute Error (MAE)
3. **Results**:
   - MAE: `$[Your_MAE_Value]` (e.g., $28,500)
   - Example prediction: 1500 sqft, 3 beds, 2 baths → `$245,000`

## 💻 Project Structure

```bash
house-price-prediction/
├── data/                  # Dataset directory
│   ├── train.csv          # Training data with features and prices
│   └── test.csv           # Test data for predictions
├── notebooks/             # Jupyter Notebooks (optional)
│   └── house_price_prediction.ipynb  # Main analysis notebook
├── outputs/               # Generated files
│   └── predictions.csv    # Model predictions on test data
├── README.md             # Project documentation (you're here!)
└── requirements.txt      # Python dependencies (optional)

```
## 🚀 How to Run
1. Clone the repo:
   ```bash
   git clone https://github.com/ARYAN15032005/SCT-ML-01

2. Install dependencies:
   ```bash
    pip install pandas scikit-learn numpy  

3.Open and run the Jupyter Notebook.

## 🤝 Contributing
Open to suggestions! Feel free to fork or submit issues.

Developed during my internship at [SkillCraft Technology] - [Aug-2025]





