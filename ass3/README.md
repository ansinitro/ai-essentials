# Assignment 3 — Neural Networks & Deep Learning Basics

---

## 📘 Overview
In this assignment, we explore the fundamentals of **Perceptrons**, **Multilayer Perceptrons (MLPs)**, and the **Backpropagation Algorithm**.  
You will design, train, and analyze a simple neural network that classifies real-world user reviews as **positive (1)** or **negative (0)** based on word features.

---

## 🎯 Objectives
- Understand how perceptrons and MLPs operate.  
- Implement the backpropagation algorithm on a sample example.  
- Explore how activation functions and optimization methods affect learning.  
- Build a simple text-based classification model.

---

## 🧩 Step 1: Data Preparation
1. **Collect Data:**  
   - Gather **at least 100 reviews** from sources like Google Maps, TripAdvisor, Kaspi.kz, IMDb, or Amazon.  
   - Example topics: restaurants, hotels, apps, movies, products, etc.

2. **Label Reviews:**  
   - Positive → `1`  
   - Negative → `0`

3. **Extract Features:**  
   - `x₁`: Number of **positive words** (e.g., good, great, nice, love, delicious)  
   - `x₂`: Number of **negative words** (e.g., bad, terrible, dirty, slow, expensive)  
   - You can use your own lexicon or existing ones like **AFINN** or **SentiWordNet**.

4. **Example Table:**
   | Review | x₁ | x₂ | y |
   |---------|----|----|---|
   | The food was great and fresh! | 2 | 0 | 1 |
   | Terrible service and cold pizza. | 0 | 2 | 0 |
   | I love this app! | 1 | 0 | 1 |
   | Horrible experience, never again. | 0 | 2 | 0 |

---

## 🧠 Step 2: Neural Network Model (Perceptrons & MLPs)

**Architecture:**
- Input Layer: 2 neurons (`x₁`, `x₂`)
- Hidden Layer: 2 neurons with **ReLU** activation
- Output Layer: 1 neuron with **Sigmoid** activation

**Implementation Notes:**
- Use **NumPy** for matrix operations.  
- Forward pass formula:  
  \[
  \hat{y} = \sigma(W_2 \cdot \text{ReLU}(W_1x + b_1) + b_2)
  \]

**Discussion:**
> A nonlinear activation (like ReLU or Tanh) allows the network to learn complex, non-linear decision boundaries.  
> Without nonlinearity, the MLP behaves like a linear model regardless of the number of layers.

---

## 🔁 Step 3: Backpropagation Algorithm (Manual Example)

Use one sample from your dataset (e.g., `x₁=2`, `x₂=1`, `y=1`):

1. Initialize all weights randomly in range `[-1, 1]`.  
2. Perform a **forward pass** to compute prediction ŷ.  
3. Compute **loss**:  
   \[
   L = \frac{1}{2}(y - \hat{y})^2
   \]
4. Compute the partial derivative  
   \[
   \frac{\partial L}{\partial v_i}
   \]
   for one output weight.
5. **Update weight:**  
   \[
   v_i^{new} = v_i - \eta \frac{\partial L}{\partial v_i}
   \]
   where learning rate `η = 0.1`.
6. Experiment with different learning rates (`η = 0.01`, `0.5`) and note the effect.

**Observation:**
- A **smaller η** → slower but stable convergence.  
- A **larger η** → faster but may cause instability or divergence.

---

## ⚙️ Step 4: Activation Functions & Optimization

1. **Activation Comparison:**
   Replace **ReLU** with **Sigmoid** or **Tanh** in the hidden layer.  
   Record how training speed and accuracy change.

2. **Optimizer Comparison:**
   Test with:
   - `SGD`
   - `Adam`
   - `RMSProp`

   Compare **convergence behavior**, **final accuracy**, and **loss curves**.

3. **Learning Rate Tuning:**
   Observe how changing the learning rate affects:
   - Stability of loss reduction
   - Speed of convergence
   - Overfitting or oscillation

---

## 📊 (Optional) Visualization
- Plot **decision boundaries** in feature space (`x₁` vs. `x₂`).  
- Visualize the training **loss curve**.  
- Create comparison plots for different activation functions and optimizers.

---

## 🧾 Deliverables
1. **Dataset file** (CSV or Excel format) with columns: `review`, `x₁`, `x₂`, `y`.  
2. **Jupyter Notebook or Python script** implementing the MLP, training, and comparison experiments.  
3. **Short report (README or PDF)** summarizing:
   - Model architecture  
   - Activation & optimizer comparison  
   - Observations and conclusions

---

## 🧩 Example Output
| Activation | Optimizer | Accuracy | Training Time (s) |
|-------------|------------|-----------|-------------------|
| ReLU | SGD | 0.80 | 0.45 |
| Tanh | Adam | 0.85 | 0.38 |
| Sigmoid | RMSProp | 0.76 | 0.42 |

---

## 🧠 Key Takeaways
- Neural networks learn by minimizing loss through **backpropagation** and **gradient descent**.  
- Nonlinear activations allow for learning complex decision boundaries.  
- Optimizers like **Adam** often provide faster, more stable convergence than vanilla SGD.  
- Proper tuning of **learning rate** is essential for efficient training.
