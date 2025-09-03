# Spam Email Classifier (Python, Machine Learning)

A simple **Machine Learning** project to classify emails as spam or not spam using the **Naive Bayes** algorithm.

##   Features
- Uses Pandas for data handling
- Scikit-learn for text processing & ML model
- Trained on SMS Spam dataset
- Accuracy ~96%

## 🛠 Tech Stack
- Python 3
- Pandas
- Scikit-learn

##   How to Run
```bash
pip install pandas scikit-learn
python spam_classifier.py


------------------Output-------------------

Accuracy: 96.75%
Classification Report:
              precision    recall  f1-score   support
           0       0.98      0.97      0.98       965
           1       0.90      0.94      0.92       150

Prediction: Spam
