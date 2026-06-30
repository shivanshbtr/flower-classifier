# Flower Classifier

This repository contains my submission for **Project 2: Flower Classifier**, completed as part of the **SoftNexis Virtual Internship Program**.

> 📌 **Note:** This project was completed as part of the SoftNexis Virtual Internship Project 2, comprising 3 tasks as outlined in the official task PDFs provided by SoftNexis.

## 📖 Project Overview

**Goal:** Classify iris flowers into three species — *setosa*, *versicolor*, and *virginica* — using petal and sepal measurements.

**Tools used:** Python, pandas, scikit-learn (Iris dataset built-in)

The project is broken into 3 tasks, each implemented as a separate, self-contained cell in the notebook:

| Task | Description |
|------|-------------|
| **Task 4** | Load the Iris dataset, separate features/labels, and split into train/test sets |
| **Task 5** | Train a k-Nearest Neighbors (k-NN) classifier and evaluate test accuracy |
| **Task 6** | Apply feature scaling (MinMaxScaler), re-train k-NN, and compare performance using a classification report and confusion matrix |

## 📂 Repository Structure

```
.
├── Flower_Classifier.ipynb   # Main Jupyter Notebook (Tasks 4–6)
├── task_4.pdf                 # Original task brief: Prepare the Data (Train/Test Split)
├── task_5.pdf                 # Original task brief: Train a k-NN Classifier
├── task_6.pdf                 # Original task brief: Feature Scaling and Evaluation
└── README.md                  # Project documentation (this file)
```

## 📊 Dataset

The project uses the classic **Iris dataset**, loaded directly via scikit-learn's built-in `load_iris()` function — no external file download needed.

It contains 150 samples (50 per species) with 4 features:
- Sepal length
- Sepal width
- Petal length
- Petal width

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/shivanshbtr/flower-classifier.git
   cd flower-classifier
   ```
2. Install the required libraries:
   ```bash
   pip install pandas scikit-learn
   ```
3. Open the notebook:
   ```bash
   jupyter notebook Flower_Classifier.ipynb
   ```
4. Run the cells in order (Task 4 → Task 5 → Task 6).

Alternatively, you can open the notebook directly in **Google Colab**.

## 📈 Results

- **Train/test split:** 70% train (105 samples), 30% test (45 samples), stratified by species
- **Task 5 (unscaled k-NN, k=5):** Test accuracy ≈ **97.78%**
- **Task 6 (scaled k-NN with MinMaxScaler, k=5):** Test accuracy ≈ **100.00%**, with a perfect confusion matrix and 1.00 precision/recall/f1-score across all three species
- Feature scaling improved performance here because k-NN relies on distance calculations, and scaling ensures no single feature (e.g., petal length) dominates the distance metric over others (e.g., sepal width)

## 🏷️ Acknowledgment

This project was completed as **Project 2 of the SoftNexis Virtual Internship Program**. The original task instructions are included in this repository as `task_4.pdf`, `task_5.pdf`, and `task_6.pdf` for reference.

## 👤 Author

**Shivansh Batra**
