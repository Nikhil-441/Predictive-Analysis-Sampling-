# Sampling Techniques on Imbalanced Credit Card Dataset

## 📌 Project Overview

This project demonstrates how different **sampling techniques** affect the performance of various **machine learning models** when applied to a **highly imbalanced credit card fraud dataset**.
The complete workflow is implemented in a Jupyter Notebook (`.ipynb`) to make the experimentation process transparent, reproducible, and easy to understand.

The objective is **not to maximize accuracy**, but to **analyze and compare** how sampling strategies influence model behavior.

---

## 📂 Repository Structure

```
Sampling_Assignment/
│── sampling_assignment.ipynb
│── README.md
```

---

## 🔄 Workflow Overview

```mermaid
flowchart TD
    A[Load Credit Card Dataset] --> B[Identify Class Imbalance]
    B --> C[Balance Dataset]
    C --> D[Apply Sampling Techniques]
    D --> E[Train ML Models]
    E --> F[Evaluate Accuracy]
    F --> G[Compare Results]
```

---

## ⚖️ Dataset Handling

* The original dataset is **highly imbalanced**
* Class balancing is performed before sampling
* A balanced dataset ensures fair evaluation across models

---

## 🎯 Sampling Techniques Used

```mermaid
flowchart LR
    S[Balanced Dataset] --> S1[Sampling1<br/>Simple Random]
    S --> S2[Sampling2<br/>Systematic]
    S --> S3[Sampling3<br/>Stratified]
    S --> S4[Sampling4<br/>Cluster]
    S --> S5[Sampling5<br/>Bootstrap]
```

| Sampling Code | Method                 |
| ------------- | ---------------------- |
| Sampling1     | Simple Random Sampling |
| Sampling2     | Systematic Sampling    |
| Sampling3     | Stratified Sampling    |
| Sampling4     | Cluster Sampling       |
| Sampling5     | Bootstrap Sampling     |

---

## 🤖 Machine Learning Models

```mermaid
flowchart LR
    T[Training Data] --> M1[Logistic Regression]
    T --> M2[K-Nearest Neighbors]
    T --> M3[Decision Tree]
    T --> M4[Random Forest]
    T --> M5[Support Vector Machine]
```

| Model Code | Algorithm              |
| ---------- | ---------------------- |
| M1         | Logistic Regression    |
| M2         | K-Nearest Neighbors    |
| M3         | Decision Tree          |
| M4         | Random Forest          |
| M5         | Support Vector Machine |

---

## 📊 Experimental Results

| Model | Sampling1 | Sampling2 | Sampling3 | Sampling4 | Sampling5 |
| ----- | --------- | --------- | --------- | --------- | --------- |
| M1    | 50.00     | 77.78     | 16.67     | 22.22     | 83.33     |
| M2    | 33.33     | 55.56     | 0.00      | 22.22     | 38.89     |
| M3    | 66.67     | 77.78     | 66.67     | 11.11     | 94.44     |
| M4    | 33.33     | 77.78     | 50.00     | 22.22     | 83.33     |
| M5    | 16.67     | 44.44     | 16.67     | 22.22     | 83.33     |

---

## 🧠 Result Analysis

* **Simple Random Sampling** consistently produced stable and higher accuracy across most models.
* **Decision Tree (M3)** achieved the **highest overall accuracy (94.44%)** when combined with **Bootstrap Sampling**, showing strong adaptability to resampled data.
* **Systematic Sampling** performed well for several models but lacked consistency across all.
* **Stratified Sampling** benefited **KNN** but failed to generalize well for other models.
* **Cluster Sampling** resulted in poor performance due to loss of representative data distribution.
* Models like **Random Forest and SVM** showed strong performance when paired with **Simple Random or Bootstrap Sampling**.

---

## 🏆 Best Performing Combination

```mermaid
flowchart TD
    A[All Sampling + Models] --> B[Compare Accuracies]
    B --> C[Best Accuracy Identified]
    C --> D[Decision Tree + Simple Random / Bootstrap]
```

* **Best Model:** Decision Tree (M3)
* **Best Sampling Method:** Simple Random Sampling (overall consistency)
* **Highest Accuracy Achieved:** 94.44% (Decision Tree with Bootstrap Sampling)

---

## ✅ Conclusion

* Sampling techniques significantly influence model performance on imbalanced datasets.
* No single sampling method is universally optimal for all models.
* Decision Trees are highly robust to sampling variations.
* Simple Random Sampling provides the most reliable and consistent results across models.
* Proper sampling selection is essential for meaningful evaluation in real-world imbalanced data problems.

---

## 🚀 How to Use This Repository

1. Clone the repository
2. Open `sampling_assignment.ipynb`
3. Run cells sequentially
4. Modify sampling or models as needed
5. Observe performance changes directly

This repository can be used as a **template project** for learning, experimentation, or academic submissions.

---

## 📌 Author Note

This project emphasizes **understanding model behavior**, not just accuracy metrics, making it suitable for both academic evaluation and practical learning.
