# 🧠 Multiclass Classification from Scratch (MLP vs Baseline)

## 📌 Overview

This project implements **multiclass classification from scratch** using:

* **Baseline Model** → Softmax (Logistic Regression)
* **MLP Model** → Multi-Layer Perceptron (Neural Network)

The goal is to compare both models on an **Obesity dataset** and analyze their performance.

---

## 📊 Dataset

* Dataset: *Obesity Dataset with Missing Values*
* Samples: ~2100
* Features: ~30+
* Target: `NObeyesdad` (multiclass)

### Problem Type

👉 Multiclass Classification

---

## ⚙️ Preprocessing Steps

1. Handle missing values:

   * Numerical → Median
   * Categorical → Mode

2. Encode categorical variables:

   * One-hot encoding

3. Encode target labels:

   * Convert categories → integers

4. Train-test split:

   * 80% Train / 20% Test

5. Feature scaling:

   * Standardization (mean = 0, std = 1)

---

## 🧩 Models Implemented

### 🔹 1. Baseline Model (Softmax)

* Linear classifier
* Uses:

  * Softmax activation
  * Cross-entropy loss
* Gradient descent updates

---

### 🔹 2. Multi-Layer Perceptron (MLP)

Architecture:

```
[Input → 128 → 64 → 32 → Output]
```

Features:

* ReLU activation (hidden layers)
* Softmax output
* Backpropagation (chain rule)
* Mini-batch gradient descent

---

## 🔁 Training Process

For both models:

1. Initialize weights
2. Forward propagation
3. Compute loss
4. Backpropagation (MLP)
5. Update weights
6. Store loss history

---

## 📈 Evaluation Metrics

* Accuracy
* Precision (weighted)
* Recall (weighted)
* F1 Score (weighted)

---

## 📊 Visualizations

### 1. Loss Curve

* Shows training loss over epochs
* MLP converges faster than baseline

### 2. Accuracy Curve (Train vs Test)

* Detects overfitting
* Shows generalization capability

### 3. Confusion Matrix

* Displays class-wise performance
* Helps identify misclassifications

### 4. Performance Comparison Chart

* Bar chart comparing metrics between models

---

## 📉 Results Summary

| Model    | Accuracy | Training Time |
| -------- | -------- | ------------- |
| Baseline | ~60–65%  | Low           |
| MLP      | ~75–85%  | Higher        |

---

## 🧠 Key Insights

* MLP outperforms baseline due to **non-linear learning**
* Mini-batch training improves convergence
* Proper preprocessing significantly impacts performance
* Loss curves show **MLP learns faster and better**

---

## ⚠️ Challenges Faced

* Handling missing values correctly
* Avoiding string-to-numeric conversion errors
* Proper loss tracking (epoch vs batch)
* Hyperparameter tuning

---

## 🚀 How to Run

1. Install dependencies:

```
pip install numpy pandas matplotlib scikit-learn
```

2. Run the notebook:

```
jupyter notebook
```

3. Open:

```
Obesity_experiment1.ipynb
```

---

## 📦 Output Function

The project includes:

```python
get_assignment_results()
```

Returns:

* Dataset details
* Model performance
* Training time
* MLP architecture

---

## 🧾 Conclusion

* Baseline model provides a simple reference
* MLP significantly improves performance
* Neural networks are better for complex patterns

---

## 👨‍💻 Author

* Implementation from scratch for academic assignment
* Focus on understanding ML fundamentals

---
