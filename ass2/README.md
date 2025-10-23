# Assignment 2 — Linear Regression, Logistic Regression, and Traffic Congestion Prediction  

---

## 📘 Assignment 1 — Linear Regression: *Cold Days in Astana*

### 🧩 Background
In Astana, the number of days with temperatures below –30 °C has been **decreasing over the years**.  
Your goal is to **build a linear regression model** to predict this trend.

---

### 🔹 Tasks

#### 1. From Scratch (Analytical Solution)
- Implement linear regression using the **Normal Equation (Least Squares Method)**.
- Train the model on the dataset since **2010**.
- Compute the **Mean Squared Error (MSE)** or **Root Mean Squared Error (RMSE)**.

#### 2. With scikit-learn
- Use `LinearRegression` from `scikit-learn`.
- Compare:
  - Coefficients and intercept  
  - Error (MSE / RMSE)  
  - Training time  
  - Predictions with your implementation  

#### 3. Prediction
Use both models to predict the **expected number of days below –30 °C** in:
- 2025  
- 2030  
- 2035  

#### 4. (Optional)
- Plot the trend line together with data points.
- Discuss: *What does this trend suggest about future winters in Astana?*

---

## 📙 Assignment 2 — Logistic Regression: *Flight Delays in Astana*

### 🧩 Background
Flight delays are common in Astana due to **extreme winter weather**.  
We want to predict whether a flight will be **delayed (1)** or **on time (0)** based on weather conditions.

---

### ✈️ Example Dataset
| Temperature (°C) | Snowfall (0/1) | Wind (m/s) | Visibility (km) | Delay (0/1) |
|------------------|----------------|-------------|------------------|--------------|
| -10 | 0 | 2 | 10 | 0 |
| -20 | 1 | 6 | 3 | 1 |
| -25 | 1 | 8 | 2 | 1 |
| -15 | 0 | 4 | 8 | 0 |
| -30 | 1 | 12 | 1 | 1 |
| -18 | 0 | 5 | 7 | 0 |
| -22 | 1 | 7 | 2 | 1 |

Target variable → `Delay (0 = on time, 1 = delayed)`

---

### 🔹 Tasks

#### 1. From Scratch
- Implement **logistic regression** using:
  - Sigmoid function  
  - Gradient descent optimization
- Train the model on the dataset above.
- Calculate **accuracy**.

#### 2. With scikit-learn
- Use `LogisticRegression` from `scikit-learn`.
- Compare:
  - Coefficients and intercept  
  - Accuracy  
  - Training time  

#### 3. Prediction
Use both models to predict **delay probability and class** for:

| Case | Temperature | Snowfall | Wind | Visibility |
|------|--------------|----------|------|-------------|
| A | –28 °C | 1 | 9 | 2 |
| B | –12 °C | 0 | 3 | 10 |

Report:
- Predicted probabilities  
- Predicted classes (0 = on time, 1 = delayed)

#### 4. (Optional)
- Plot delay probability as a function of **wind speed** (keep other variables fixed).
- Interpret how weather conditions impact delays.

---

## 📗 Assignment 3 — Road Traffic Congestion in Astana

### 🧩 Background
Astana often experiences **heavy traffic congestion** during:
- Rush hours  
- Bad weather  
- Major city events  

You are given a dataset (`traffic_congestion_astana.csv`) with traffic and weather data.

---

### 🧾 Dataset Description

| Feature | Description |
|----------|--------------|
| `hour` | Hour of the day (0–23) |
| `day_of_week` | Day of the week (0 = Monday, 6 = Sunday) |
| `temperature` | Temperature in °C |
| `precipitation` | Precipitation in mm |
| `event` | 0 = No event, 1 = Event (concert, match, etc.) |
| `congestion` | Target variable: 0 = No congestion, 1 = Congestion |

---

### 🔹 Tasks

#### 1. From Scratch
- Implement:
  - **Support Vector Machine (SVM)** classifier using Python + NumPy  
  - **Decision Tree** classifier (limit `max_depth = 3` for simplicity)
- Train both models on the dataset.
- Calculate:
  - **Accuracy**
  - **Precision**
  - **Recall**

#### 2. With scikit-learn
- Use:
  - `sklearn.svm.SVC` for SVM  
  - `sklearn.tree.DecisionTreeClassifier` for Decision Tree
- Compare:
  - Accuracy, Precision, Recall  
  - Training time  
  - Predictions with your implementations

#### 3. Prediction
Use both models to predict congestion for the following cases:

| Case | hour | day_of_week | temperature | precipitation | event |
|------|------|--------------|--------------|----------------|--------|
| A | 8 | 2 (Wed) | -15 | 12 | 1 |
| B | 14 | 5 (Sat) | 25 | 0 | 0 |

Report:
- Predicted class (0/1)
- Predicted probability (if available)

#### 4. (Optional) Visualization
- Plot **decision boundaries** using two selected features (e.g., `hour` vs `precipitation`).  
- Interpret which features most influence congestion.

---

## 🧠 Summary of Models Used

| Problem | From Scratch | With scikit-learn | Evaluation Metrics |
|----------|---------------|-------------------|--------------------|
| Linear Regression | Normal Equation | LinearRegression | MSE / RMSE |
| Logistic Regression | Gradient Descent | LogisticRegression | Accuracy |
| Traffic Congestion | SVM / Decision Tree | SVC / DecisionTreeClassifier | Accuracy, Precision, Recall |

---

## 💡 Recommended Python Libraries
- `numpy`  
- `pandas`  
- `scikit-learn`  
- `matplotlib` *(optional for visualization)*  
- `time` *(for performance comparison)*  
