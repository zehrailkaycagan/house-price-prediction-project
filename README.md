# 🏠 Real Estate Price Prediction Project

This project contains a **linear regression** analysis aimed at predicting real estate prices using machine learning techniques. The project has been developed to forecast real estate prices using factors such as property size and proximity to metro stations.

## 📊 Project Overview

This analysis is designed to identify key factors affecting real estate prices and make future price predictions. The project is implemented using a linear regression model with the **scikit-learn** library.

## 🎯 Project Objectives

- Analyze factors affecting real estate prices
- Make price predictions using linear regression model
- Evaluate model performance
- Conduct statistical significance tests

## 📈 Dataset

The project uses a dataset containing **100 observations** with the following features:

### Features
- **`boyut`**: Property size in square meters (m²)
- **`metro_yakinlik`**: Distance to metro station (minutes)

### Target Variable
- **`fiyat`**: Real estate price (TL)

### Dataset Statistics
- **Total Number of Observations**: 100
- **Number of Features**: 2 (boyut, metro_yakinlik)
- **Data Format**: CSV

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib**: Data visualization
- **Seaborn**: Advanced data visualization
- **Scikit-learn**: Machine learning models

## 📋 Installation and Setup

### Requirements
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Running the Project
1. Navigate to the project directory
2. Start Jupyter Notebook:
```bash
jupyter notebook
```
3. Open the `emlak.ipynb` file
4. Run the cells sequentially

## 📊 Analysis Process

### 1. Data Exploration
- General structure of the dataset was examined
- Basic statistical summaries were created
- Data distributions were visualized

### 2. Model Creation
- **Linear Regression** model was applied
- Independent variables: `boyut` and `metro_yakinlik`
- Dependent variable: `fiyat`

### 3. Model Evaluation
- **R² Score**: Model's explanatory power
- **Adjusted R²**: Score adjusted for number of features
- **F-Statistic**: Statistical significance test
- **P-Values**: Significance levels of features

## 📈 Results

### Model Performance
- **R² Score**: ~0.826 (Variables explain 82.6% of price variance)
- **Adjusted R²**: ~0.822
- **Model Status**: Shows good performance

### Feature Analysis
| Feature | Coefficient | P-Value | Significance |
|---------|-------------|---------|--------------|
| Size | Positive | < 0.05 | ✅ Significant |
| Metro Proximity | Negative | < 0.05 | ✅ Significant |

### Key Findings
- **Size**: As property size increases, price increases
- **Metro Proximity**: As proximity to metro increases, price increases
- Both factors are statistically significant

## 🎯 Prediction Examples

The model can make price predictions for new properties:

```python
# Example prediction
new_property = pd.DataFrame({
    'boyut': [120], 
    'metro_yakinlik': [10]
})
predicted_price = reg.predict(new_property)
```

## 📁 Project Structure

```
emlakProje/
├── emlak.ipynb          # Main analysis notebook
├── emlak_fiyat          # Dataset (CSV format)
└── README.md            # Project documentation
```
