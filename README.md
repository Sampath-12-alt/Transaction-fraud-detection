# Transaction Fraud Detection

A machine learning project for detecting fraudulent credit card transactions using various classification algorithms.

## 📋 Project Overview

This project implements multiple machine learning models to identify fraudulent transactions. It includes implementations of:
- Decision Tree
- K-Nearest Neighbor (KNN)
- Logistic Regression
- Support Vector Machines (SVM)

## 📁 Project Structure

```
transaction-fraud-detection/
├── Code/                          # Jupyter notebooks
├── data/                          # Dataset directory
│   ├── raw/                       # Original dataset (add creditcard.csv here)
│   └── processed/                 # Processed data
├── models/                        # Trained model files
├── notebooks/                     # Additional notebooks
├── api/                           # API endpoints
├── functions/                     # Helper functions
├── requirements.txt               # Python dependencies
├── .gitignore                     # Git ignore rules
└── README.md                      # This file
```

## 🔧 Installation

### Prerequisites
- Python 3.8+
- pip or conda

### Setup

1. Clone the repository:
```bash
git clone https://github.com/Sampath-12-alt/Transaction-fraud-detection.git
cd transaction-fraud-detection
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Add the dataset:
   - Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
   - Place it in the `data/raw/` folder

## 📊 Dataset

The project uses the **Credit Card Fraud Detection** dataset from Kaggle:
- **Size**: 284,807 transactions
- **Features**: 31 (V1-V28 are PCA-transformed, Amount, Time, Class)
- **Classes**: Binary (0: legitimate, 1: fraudulent)
- **Imbalance**: ~0.17% fraud cases

## 🚀 Usage

1. Open Jupyter notebooks:
```bash
jupyter notebook
```

2. Navigate to `Code/` or `notebooks/` folder and run the notebooks

## 📈 Model Performance

Expected results (varies based on validation approach):
- **Decision Tree**: ~99.5% accuracy
- **KNN**: ~99.7% accuracy
- **Logistic Regression**: ~99.9% accuracy
- **SVM**: ~99.8% accuracy

## 🔍 Key Features

- Data exploration and visualization
- Data preprocessing and feature scaling
- Model training and evaluation
- Cross-validation
- Performance metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC)

## 📝 Requirements

See `requirements.txt` for all dependencies. Main libraries:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- jupyter

## 🤝 Contributing

Feel free to fork and contribute improvements!

## 📄 License

This project is open source and available under the MIT License.

---

**Last Updated**: June 28, 2026
