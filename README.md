# Spam Message Classification using Machine Learning

## 📌 Project Overview

Spam Email Detection is a Machine Learning project that automatically classifies emails or messages as **Spam** or **Ham (Not Spam)**. The project applies Natural Language Processing (NLP) techniques to convert text into numerical features and compares multiple Machine Learning algorithms to identify the best-performing classifier.

---

## 🎯 Objectives

- Detect spam emails automatically.
- Preprocess textual data for machine learning.
- Convert text into numerical features using TF-IDF Vectorization.
- Train multiple Machine Learning classification models.
- Compare the performance of different classifiers.
- Select the most accurate model for spam detection.

---

## 📂 Dataset

The dataset consists of email/message text along with their corresponding labels.

### Features

| Column | Description |
|---------|-------------|
| `text` | Email or message content |
| `text_type` | Label indicating whether the message is Spam or Ham |

### Target Variable

- **Spam**
- **Ham (Not Spam)**

---

## 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- NumPy

---

## 📚 Machine Learning Algorithms Used

- Support Vector Machine (SVM)
- Decision Tree Classifier
- Random Forest Classifier
- Multinomial Naive Bayes

---

## 🔄 Project Workflow

1. Import required libraries.
2. Load the spam dataset.
3. Encode class labels using LabelEncoder.
4. Convert text into numerical vectors using TF-IDF.
5. Split the dataset into training and testing sets.
6. Train multiple Machine Learning models.
7. Predict the labels for test data.
8. Evaluate model performance using accuracy and confusion matrix.
9. Compare all models and identify the best performer.

---

## 📊 Evaluation Metrics

The models are evaluated using:

- Accuracy Score
- Confusion Matrix

---

## 📁 Project Structure

```
Spam-Email-Detection/
│
├── Spam_Email_Detection.ipynb
├── spamdata.csv
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Spam-Email-Detection.git
```

Navigate to the project folder:

```bash
cd Spam-Email-Detection
```

Install the required libraries:

```bash
pip install pandas numpy scikit-learn
```

---

## ▶️ How to Run

1. Open the project in **Google Colab** or **Jupyter Notebook**.
2. Upload the dataset (`spamdata.csv`).
3. Run all cells sequentially.
4. View the accuracy and confusion matrix for each model.

---

## 📈 Results

The project compares the performance of the following models:

- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Multinomial Naive Bayes

The model with the highest accuracy can be selected as the final spam classifier.

---

## 💡 Applications

- Email Spam Filtering
- SMS Spam Detection
- Social Media Message Classification
- Phishing Detection
- Cybersecurity Systems
- Automated Email Management

---

## 🔮 Future Enhancements

- Perform advanced text preprocessing (stemming and lemmatization).
- Use Word Embeddings (Word2Vec, GloVe).
- Apply Deep Learning models such as LSTM or BERT.
- Deploy the model using Flask or Streamlit.
- Integrate with real-time email systems for live spam detection.

---

## 📦 Python Libraries

```text
pandas
numpy
scikit-learn
```

---

## 👩‍💻 Author

**Bhargavi Puligedda**

Artificial Intelligence & Machine Learning Student

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
