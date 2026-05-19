# Titanic - Machine Learning from Disaster

Kaggle Competition: Predict which passengers survived the Titanic disaster

## Setup Instructions

### 1. Download Data
- Go to: https://www.kaggle.com/competitions/titanic/data
- Download `train.csv` and `test.csv`
- Place both files in this directory

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
- Open `titanic_submission.ipynb` in Jupyter or VS Code
- Run all cells (Cell → Run All)
- This will generate `submission.csv`

### 4. Submit to Kaggle
- Go to: https://www.kaggle.com/competitions/titanic/submit
- Upload the `submission.csv` file
- View your score on the leaderboard

## Project Structure

```
.
├── titanic_submission.ipynb    # Main notebook with full pipeline
├── requirements.txt             # Python dependencies
├── README.md                    # This file
├── train.csv                   # Training data (download from Kaggle)
├── test.csv                    # Test data (download from Kaggle)
└── submission.csv              # Output file (generated)
```

## Model Details

- **Algorithm**: Logistic Regression
- **Features Used**: Pclass, Sex, Age, SibSp, Parch, Fare, Embarked
- **Preprocessing**: 
  - Missing Age → filled with mean
  - Missing Embarked → filled with mode
  - Categorical encoding: Sex (0/1), Embarked (0/1/2)

## Expected Performance
- Training Accuracy: ~80%
- Validation Accuracy: ~78-81%

## Tips for Improvement

1. **Feature Engineering**: Create new features like family size
2. **Model Ensemble**: Combine multiple models
3. **Hyperparameter Tuning**: Use GridSearchCV
4. **Cross-Validation**: Use k-fold cross-validation

---
**Created for Kaggle Competition**
