# 📧 Phishing Email Detector

A beginner-friendly **Machine Learning** project built in Python using **TF-IDF vectorization** and **Logistic Regression** to classify email messages as either **Phishing** or **Safe**.

---

## ✨ Features

- **Text Feature Extraction**: Converts raw email text into numerical feature vectors using `TfidfVectorizer`.
- **Supervised Classification**: Trains a `LogisticRegression` classifier on labeled phishing and legitimate email examples.
- **Model Evaluation**: Evaluates predictions with `accuracy_score` and displays a `confusion_matrix`.
- **Interactive Testing**: Prompts the user to input any custom email message and outputs a `Phishing` or `Safe` prediction.

---

## 🛠️ Tech Stack

- **Language**: Python 3
- **Environment**: Google Colab / Jupyter Notebook
- **Libraries**: `pandas`, `scikit-learn`
- **Techniques**: TF-IDF (`TfidfVectorizer`), Logistic Regression, Stratified Train-Test Split

---

## 📂 Project Structure

```text
phishing-email-detector/
├── Phishing_Email_Detection.ipynb      # Notebook with dataset, model training, evaluation & prediction
├── Screenshot 2026-12-11 094805.png    # Sample prediction: Safe email
├── Screenshot 2026-12-11 094839.png    # Sample prediction: Phishing email
└── README.md
```

---

## 🚀 Getting Started

### Option 1: Run in Google Colab

1. Upload or open `Phishing_Email_Detection.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run each cell sequentially from top to bottom.
3. Enter a custom email message when prompted to view the model's classification.

### Option 2: Run Locally with Jupyter

```bash
git clone https://github.com/Balaji210907/phishing-email-detector.git
cd phishing-email-detector
pip install pandas scikit-learn notebook
jupyter notebook Phishing_Email_Detection.ipynb
```

---

## ⚙️ How It Works

1. **Dataset Preparation**: Loads a labeled sample dataset of 16 email messages (`Phishing` vs. `Safe`).
2. **Train/Test Split**: Splits the dataset (`75%` training, `25%` testing) using stratified sampling (`random_state=42`).
3. **Vectorization**: Transforms email text into TF-IDF feature vectors.
4. **Training & Evaluation**: Fits a Logistic Regression model and prints test accuracy and the confusion matrix.
5. **Prediction**: Accepts user input via `input()` and predicts whether the message is `Phishing` or `Safe`.

---

## 📸 Screenshots

| Safe Email Classification | Phishing Email Classification |
| :---: | :---: |
| ![Safe Email Prediction](Screenshot%202026-12-11%20094805.png) | ![Phishing Email Prediction](Screenshot%202026-12-11%20094839.png) |

---

## ⚠️ Note

This project uses a small, sample educational dataset for learning NLP and binary text classification fundamentals. For real-world email security, train on large labeled corpora and combine ML models with header checks (SPF, DKIM, DMARC) and URL analysis.
