# Data Directory

## Structure

```
Data/
├── raw/              # Original dataset (download and place here)
├── processed/        # Cleaned and processed data
└── README.md         # This file
```

## Dataset Setup

### Step 1: Download the Dataset

1. Go to [Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
2. Download `creditcard.csv`
3. Place it in the `raw/` folder

### Step 2: Dataset Information

- **File**: `creditcard.csv`
- **Size**: ~150 MB
- **Rows**: 284,807 transactions
- **Columns**: 31

### Feature Description

- `Time`: Seconds elapsed between this transaction and the first transaction
- `V1-V28`: Principal components from PCA transformation
- `Amount`: Transaction amount
- `Class`: Target variable (0 = legitimate, 1 = fraudulent)

### Data Imbalance

- Legitimate transactions: 99.83%
- Fraudulent transactions: 0.17%

## Usage in Notebooks

Load data using:
```python
import pandas as pd

df = pd.read_csv('Data/raw/creditcard.csv')
```

## Notes

- The dataset is highly imbalanced - consider using appropriate techniques (SMOTE, class weights, etc.)
- V1-V28 features are already normalized using PCA
- Amount and Time features may need scaling
