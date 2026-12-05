# Thyroid Disease Detection Using Machine Learning

A desktop machine learning application built with Python and Tkinter to detect thyroid disorders from patient clinical records and hormone test results. It lets you load the dataset, clean and balance the classes, train and compare three classifiers (Naive Bayes, SVM, and Random Forest), and run predictions on new test data through a simple point-and-click interface.

## Why This Project

Diagnosing thyroid conditions traditionally involves physical exams alongside multiple blood tests for hormones like TSH, T3, and T4. Catching thyroid disorders early makes treatment much easier and avoids unnecessary follow-up procedures. This project explores how standard classification models perform on clinical thyroid records and packages the full workflow—from preprocessing to prediction—into an interactive desktop tool.

## Features

- **Dataset Inspection:** Load `hypothyroid.csv`, view the raw records inside the GUI, and plot the class distribution (`N` for Normal vs. `P` for Thyroid Presence).
- **Automated Preprocessing:** Handles missing values, converts hormone lab measurements to floats, label-encodes categorical columns, normalizes features using `StandardScaler`, and balances the minority class with **SMOTE** before creating an 80/20 train-test split.
- **Model Training & Confusion Matrices:** Train and evaluate **Gaussian Naive Bayes**, **Support Vector Machine (SVM)**, and **Random Forest** classifiers with Accuracy, Precision, Recall, macro F1 Score, and Seaborn confusion matrix heatmaps.
- **Model Comparison Chart:** Side-by-side bar chart comparing all three algorithms across every evaluation metric.
- **Test Data Prediction:** Upload an unlabeled CSV (such as `ThyroidDisease/Dataset/testData.csv`) and classify each patient record using the trained Random Forest model.

## Dataset Overview

The dataset (`ThyroidDisease/Dataset/hypothyroid.csv`) contains **3,772 patient records** across **29 input attributes** and 1 target column (`binaryClass`):

- **Demographics & History:** `age`, `sex`, `on thyroxine`, `query on thyroxine`, `on antithyroid medication`, `sick`, `pregnant`, `thyroid surgery`, `I131 treatment`, `query hypothyroid`, `query hyperthyroid`, `lithium`, `goitre`, `tumor`, `hypopituitary`, `psych`
- **Lab Measurements & Flags:** `TSH`, `T3`, `TT4`, `T4U`, `FTI`, `TBG` (along with their `*_measured` boolean flags)
- **Metadata:** `referral source`
- **Target (`binaryClass`):** `P` (Thyroid disorder present) or `N` (Normal)

Because the raw dataset is imbalanced, applying SMOTE brings the resampled dataset to **6,962 records** (5,569 used for training and 1,393 for testing).

## Model Results

On the 80/20 balanced split documented in `ThyroidDisease/SCREENS.docx`, the three models achieved:

| Algorithm | Accuracy | Notes |
| --- | --- | --- |
| Gaussian Naive Bayes | ~57% | Fast baseline, struggles with correlated clinical features |
| Support Vector Machine (SVC) | ~98% | Strong separation after `StandardScaler` normalization |
| Random Forest | ~99% | Best overall performance; used for test-set predictions |

*(Exact percentages vary slightly across runs because the dataset is shuffled before resampling and splitting.)*

## Repository Structure

```text
├── ThyroidDisease/
│   ├── ThyroidDiseaseDetection.py   # Main Tkinter GUI + ML pipeline
│   ├── run.bat                      # Windows launcher script
│   ├── SCREENS.docx                 # Output screenshots and walkthrough
│   └── Dataset/
│       ├── hypothyroid.csv          # Main labeled training dataset
│       └── testData.csv             # Sample unlabeled records for prediction
├── Dataset/
│   └── hypothyroid.csv              # Original raw copy of the dataset (with '?' placeholders)
├── DETECTION OF THYROID DISORDERS USING MACHINE LEARNING APPOARCH.docx  # Project documentation
├── Main.py                          # Early prototype script
├── run.bat                          # Root launcher script
├── requirements.txt                 # Python dependencies
└── LICENSE                          # MIT License
```

## Getting Started

### Prerequisites

- Python 3.8 or higher (with `tkinter` included—bundled by default on Windows and macOS; on Ubuntu/Debian install via `sudo apt-get install python3-tk`)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/priyanshu-0605/Thyroid-Disease-Detection.git
   cd Thyroid-Disease-Detection
   ```

2. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

Navigate to the `ThyroidDisease` folder and run the GUI script:

```bash
cd ThyroidDisease
python ThyroidDiseaseDetection.py
```

On Windows, you can also double-click `ThyroidDisease/run.bat`.

### Workflow Inside the App

1. Click **Upload Thyroid Dataset** and select `ThyroidDisease/Dataset/hypothyroid.csv`. Close the distribution chart to continue.
2. Click **Preprocess Dataset** to encode features, scale values, apply SMOTE, and split the data.
3. Run **Run Naive Bayes Algorithm**, **Run SVM Algorithm**, and **Run Random Forest Algorithm** in order (closing each confusion matrix plot before clicking the next button).
4. Click **Comparison Graph** to view the side-by-side metric comparison.
5. Click **Predict Disease from Test Data** and select `ThyroidDisease/Dataset/testData.csv` to see predictions for each test row.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
