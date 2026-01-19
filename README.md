# 🧠 Machine Learning Algorithms From Scratch

### A Comparative Study: Linear Regression (Loops vs. Vectorized vs. TensorFlow)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview
This project is a deep dive into the mathematical and computational mechanics of **Linear Regression**. Instead of simply importing libraries, I implemented the algorithm from the ground up to demonstrate the impact of **Vectorization** on training speed and efficiency.

We compare four distinct implementations on the **California Housing Dataset**:
1.  **Iterative (From Scratch):** Pure Python loops (to understand the raw logic).
2.  **Vectorized (From Scratch):** NumPy Matrix operations (to demonstrate optimization).
3.  **Scikit-Learn:** The industry standard (OLS/Normal Equation).
4.  **TensorFlow:** A Deep Learning approach (Single-Neuron Neural Network).

## 📊 Key Results & Observations
The primary goal was to visualize the performance gap between iterative loops and vectorized operations.

| Implementation | Training Time | Accuracy (R2) | Scalability |
| :--- | :--- | :--- | :--- |
| **Normal (Loops)** | 🔴 Very Slow | Low* | Poor |
| **Vectorized (NumPy)** | 🟢 Fast | High | Good |
| **Scikit-Learn** | ⚡ Instant | Best | Best (CPU) |
| **TensorFlow** | 🟠 Medium | High | Best (GPU/Big Data) |

*> Note: The Iterative model was restricted to fewer iterations to prevent execution timeouts, resulting in lower accuracy.*

**Key Takeaway:** Vectorization reduced training time by over **100x** compared to standard loops, proving the necessity of Linear Algebra in Machine Learning.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** NumPy, Pandas, Matplotlib, Seaborn
* **Frameworks:** Scikit-Learn, TensorFlow/Keras
* **Tools:** Jupyter Notebook

## 📂 Project Structure
```bash
├── linear_regression_study.ipynb   # Main analysis notebook
├── README.md                       # Project documentation
└── requirements.txt                # Dependencies# machine-learning-algorithms-from-scratch
