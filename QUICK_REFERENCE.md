# Quick Reference Guide - Data Science Project

## 🎯 Project at a Glance

**Objective:** Comprehensive analysis of Superstore Sales data with predictive modeling  
**Dataset:** 500 records × 9 features  
**Time to Complete:** 2-3 hours for full execution  

---

## 📊 Key Metrics Reference

### Statistical Measures

| Metric | Formula | Interpretation |
|--------|---------|-----------------|
| **Mean (μ)** | Σx / n | Average value |
| **Median** | Middle value | Center position (resistant to outliers) |
| **Std Dev (σ)** | √(Σ(x-μ)²/n) | Spread around mean |
| **Variance (σ²)** | Σ(x-μ)²/n | Squared spread |
| **Skewness** | E[(X-μ)³]/σ³ | Asymmetry of distribution |
| **Kurtosis** | E[(X-μ)⁴]/σ⁴ - 3 | Tail heaviness |

### Skewness Interpretation
- **-1 to -0.5:** Left skewed (tail on left)
- **-0.5 to 0.5:** Fairly symmetric
- **0.5 to 1:** Right skewed (tail on right)

### Outlier Detection (IQR Method)
- Q1 = 25th percentile
- Q3 = 75th percentile
- IQR = Q3 - Q1
- Lower Bound = Q1 - 1.5 × IQR
- Upper Bound = Q3 + 1.5 × IQR
- **Outliers:** Points outside [Lower Bound, Upper Bound]

---

## 🔗 Correlation Analysis

**Correlation Coefficient (Pearson r)**
- Range: -1 to +1
- **1.0:** Perfect positive correlation
- **0.5 to 1.0:** Strong positive correlation
- **0.3 to 0.5:** Moderate positive correlation
- **0 to 0.3:** Weak positive correlation
- **0:** No correlation
- **-1 to 0:** Negative correlations (reverse scale)

### Interpretation Examples
| Correlation | Meaning |
|-------------|---------|
| 0.6324 | Sales ↑ when Profit ↑ (Strong) |
| -0.3245 | Profit ↓ when Discount ↑ (Moderate negative) |
| 0.4521 | Sales ↑ when Quantity ↑ (Moderate) |

---

## 🎲 Regression Models

### Simple Linear Regression
**Formula:** ŷ = β₀ + β₁x

Where:
- ŷ = Predicted value
- β₀ = Intercept (y-value when x=0)
- β₁ = Slope (change in y per unit x)
- x = Independent variable

**Example:** Sales = 2145.32 + 256.78 × Quantity
- Intercept: $2,145.32 (baseline sales)
- Slope: $256.78 (additional sales per unit)

### Multiple Linear Regression
**Formula:** ŷ = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ

**Example:** Sales = 2456.11 + 315.42 × Quantity - 1234.56 × Discount
- Each coefficient represents independent effect
- Quantity increases Sales by $315.42 per unit
- Discount decreases Sales by $1,234.56 per unit

---

## 📈 Model Evaluation Metrics

### Regression Metrics

| Metric | Formula | Range | Better Is |
|--------|---------|-------|-----------|
| **MSE** | Σ(y - ŷ)² / n | [0, ∞) | Lower |
| **RMSE** | √MSE | [0, ∞) | Lower |
| **MAE** | Σ\|y - ŷ\| / n | [0, ∞) | Lower |
| **R² Score** | 1 - (SS_res / SS_tot) | (-∞, 1] | Higher |

**Interpretation:**
- **MSE/RMSE:** Average prediction error (in units of target)
- **MAE:** Average absolute difference
- **R²:** Proportion of variance explained (0.5 = 50% of variance explained)

### Classification Metrics

| Metric | Formula | Interpretation |
|--------|---------|-----------------|
| **Accuracy** | (TP + TN) / (TP + TN + FP + FN) | Overall correctness |
| **Precision** | TP / (TP + FP) | True positive rate (positive predictions) |
| **Recall** | TP / (TP + FN) | True positive rate (actual positives) |
| **F1-Score** | 2 × (Precision × Recall) / (Precision + Recall) | Harmonic mean of P&R |

**Confusion Matrix Components:**
- **TP (True Positive):** Correctly predicted positive
- **TN (True Negative):** Correctly predicted negative
- **FP (False Positive):** Incorrectly predicted positive (Type I error)
- **FN (False Negative):** Incorrectly predicted negative (Type II error)

---

## ✋ Overfitting vs Underfitting

### Overfitting
```
Training Accuracy: 98%
Test Accuracy: 65%
→ Problem: Model memorized training data
```

**Solutions:**
- Regularization (L1, L2)
- Reduce model complexity
- Increase training data
- Cross-validation
- Early stopping

### Underfitting
```
Training Accuracy: 60%
Test Accuracy: 58%
→ Problem: Model too simple
```

**Solutions:**
- Increase model complexity
- Add features
- Train longer
- Use powerful algorithms
- Remove regularization

---

## 🔄 Data Science Workflow

```
1. Load Data
   ↓
2. Explore (EDA)
   ↓
3. Clean Data (Missing values, outliers)
   ↓
4. Feature Engineering
   ↓
5. Split Data (Train/Test)
   ↓
6. Build Models
   ↓
7. Evaluate Models
   ↓
8. Tune Hyperparameters
   ↓
9. Deploy & Monitor
```

---

## 📊 Data Types

### Quantitative (Numerical)
- **Continuous:** Sales, Profit, Discount (any value)
- **Discrete:** Quantity (whole numbers)

### Qualitative (Categorical)
- **Nominal:** Product_Category, Region (no order)
- **Ordinal:** Customer_Segment (has order)

---

## 🎓 Key Concepts

### Normal Distribution
- Bell-shaped curve
- Skewness ≈ 0
- Kurtosis ≈ 0
- 68% within 1σ, 95% within 2σ, 99.7% within 3σ

### Train/Validation/Test Split
- **Training Set (60%):** Build model
- **Validation Set (20%):** Tune parameters
- **Test Set (20%):** Final evaluation

### Cross-Validation
- **K-Fold:** Split data into k parts, train k times
- Reduces variance in performance estimates
- Better use of limited data

---

## 💻 Common Code Patterns

### Load & Explore
```python
import pandas as pd
df = pd.read_csv('data.csv')
df.info()          # Data types and missing values
df.describe()      # Statistical summary
```

### Check Correlations
```python
df.corr()                      # Correlation matrix
df['A'].corr(df['B'])          # Specific correlation
```

### Split Data
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

### Build & Evaluate
```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score, mean_squared_error

model = LinearRegression()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

r2 = r2_score(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
```

---

## 📋 Project Checklist

- [ ] Load and understand data
- [ ] Perform univariate analysis
- [ ] Perform bivariate analysis
- [ ] Perform multivariate analysis
- [ ] Check for missing values
- [ ] Detect and analyze outliers
- [ ] Calculate statistical measures
- [ ] Analyze data distribution
- [ ] Build regression models
- [ ] Convert to classification
- [ ] Evaluate all models
- [ ] Create visualizations
- [ ] Document findings
- [ ] Provide recommendations

---

## 🎯 Success Criteria

✅ Understand data structure and types  
✅ Identify patterns and relationships  
✅ Handle data quality issues appropriately  
✅ Build multiple models with explanations  
✅ Evaluate models with appropriate metrics  
✅ Provide actionable insights  
✅ Clear visualizations and documentation  

---

## 🔗 Useful Resources

- **Scikit-learn:** https://scikit-learn.org/
- **Pandas:** https://pandas.pydata.org/
- **NumPy:** https://numpy.org/
- **Matplotlib:** https://matplotlib.org/
- **Seaborn:** https://seaborn.pydata.org/
- **Statistics:** https://www.khanacademy.org/math/statistics-probability

---

**Created:** February 20, 2026  
**For:** Exploratory Data Analysis and Sales Prediction Project
