# 🌍 Natural Language Processing for Disaster Tweet Classification

A machine learning and Natural Language Processing (NLP) project that automatically classifies tweets as **real disaster-related** or **non-disaster** using text preprocessing, feature engineering, and machine learning models.

This project was developed as a solution for the Kaggle competition **Natural Language Processing with Disaster Tweets**.

---

## 📌 Project Overview

Social media platforms like Twitter generate millions of posts every day, many of which contain valuable information during emergencies. However, distinguishing real disaster reports from unrelated tweets is a challenging task.

This project applies Natural Language Processing techniques and machine learning algorithms to automatically classify tweets into two categories:

- 🚨 Disaster Tweet
- 💬 Non-Disaster Tweet

The notebook demonstrates the complete NLP workflow, from text cleaning and feature extraction to model training and Kaggle submission generation.

---

## 🚀 Features

- Text preprocessing and cleaning
- Tokenization
- Stopword removal
- URL, punctuation, and special character removal
- TF-IDF feature extraction
- Machine Learning classification
- Model evaluation
- Kaggle submission generation
- Prediction on unseen tweets
- Jupyter Notebook implementation

---

## 🧠 Machine Learning Pipeline

The project includes the following stages:

- Data Cleaning
- Text Normalization
- Tokenization
- Stopword Removal
- TF-IDF Vectorization
- Feature Engineering
- Model Training
- Performance Evaluation
- Test Prediction
- Kaggle Submission File Generation

---

## 📂 Dataset

The dataset is provided by the Kaggle competition:

**Natural Language Processing with Disaster Tweets**

Competition Link:

https://www.kaggle.com/competitions/nlp-getting-started

Dataset includes:

- train.csv
- test.csv
- sample_submission.csv

Each tweet is labeled as:

- **0** → Not a Disaster
- **1** → Disaster

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- Regex
- Jupyter Notebook

---

## 📁 Project Structure

```
Natural_Language_Processing/
│
├── nlp.ipynb
├── train.csv
├── test.csv
├── sample_submission.csv
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/SmbatSimonyan/Natural_Language_Processing.git
```

Move into the project

```bash
cd Natural_Language_Processing
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook

```
nlp.ipynb
```

---

## ▶️ Usage

Run all notebook cells to:

1. Load the dataset
2. Clean tweet text
3. Preprocess and vectorize text
4. Train the classifier
5. Evaluate model performance
6. Predict disaster tweets
7. Generate Kaggle submission

---

## 📊 Model Evaluation

Performance can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC (if implemented)
- Confusion Matrix
- Cross Validation

---

## 📈 Future Improvements

- BERT
- RoBERTa
- DistilBERT
- XGBoost
- LightGBM
- Hyperparameter Optimization
- Ensemble Learning
- Streamlit Web App
- FastAPI REST API

---

## 💻 Requirements

- Python 3.10+
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🤝 Contributing

Contributions are welcome!

Feel free to fork this repository and submit a Pull Request.

---

## 👨‍💻 Author

**Smbat Simonyan**

GitHub:
https://github.com/SmbatSimonyan

---

## 📚 Competition

Kaggle

Natural Language Processing with Disaster Tweets

https://www.kaggle.com/competitions/nlp-getting-started

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.