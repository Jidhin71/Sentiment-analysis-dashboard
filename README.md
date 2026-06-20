# 📱 Customer Review Sentiment Analysis Dashboard

🔗 **Live Demo:** [Click here to view the deployed app](https://sentiment-analysis-dashboard-deployment.streamlit.app/)


A Machine Learning + NLP project that analyzes customer mobile phone reviews and classifies them into **Positive**, **Negative**, or **Neutral** sentiment. The project includes an interactive **Streamlit dashboard** for data exploration, model comparison, and live sentiment prediction.

---


## 📌 Project Overview

This project takes raw customer reviews (title, body, and rating) and:
- Cleans and preprocesses the text
- Converts reviews into numerical features using **TF-IDF**
- Trains and compares three classification models
- Deploys the best model in an interactive **Streamlit dashboard**

---

## 🎯 Objective

To automatically classify customer reviews into sentiment categories, helping businesses quickly understand customer satisfaction without manually reading every review.

---

## 🗂️ Dataset

- **Source:** Customer mobile phone reviews (`Dataset.xlsx`)
- **Columns used:** `title`, `body`, `rating`
- **Sentiment Labeling Logic:**
  | Rating | Sentiment |
  |---|---|
  | 4, 5 | Positive |
  | 3 | Neutral |
  | 1, 2 | Negative |

---

## 🛠️ Tech Stack

| Category | Tools/Libraries |
|---|---|
| Language | Python |
| Data Handling | Pandas, NumPy |
| NLP | Regex, Scikit-learn (Stopwords, TF-IDF) |
| Visualization | Matplotlib, Seaborn, WordCloud |
| ML Models | Logistic Regression, Naive Bayes, Linear SVC |
| Deployment | Streamlit |
| Model Saving | Joblib |

---

## ⚙️ Project Workflow

1. **Data Cleaning** — Lowercasing, removing punctuation/numbers, stopword removal
2. **Feature Engineering** — Combined `title` + `body` into `full_review`, added `char_count` and `word_count`
3. **Exploratory Data Analysis (EDA)** — Rating distribution, sentiment distribution, review length, top frequent words, word cloud
4. **Text Vectorization** — TF-IDF (`max_features=5000`)
5. **Model Training** — Logistic Regression, Naive Bayes, Linear SVC
6. **Model Evaluation** — Accuracy comparison, confusion matrix, classification report
7. **Deployment** — Streamlit dashboard for visualization and live prediction

---

## 📊 Model Performance

| Model | Accuracy |
|---|---|
| **Logistic Regression** | **77.78%** ✅ Best |
| Linear SVC | 77.43% |
| Naive Bayes | 71.18% |

**Best Performing Model:** Logistic Regression — chosen for its high accuracy, efficiency on high-dimensional sparse TF-IDF data, and strong performance on linearly separable sentiment classes.

---

## 🖥️ Dashboard Features

The Streamlit dashboard has 5 sections, accessible from the sidebar:

| Page | Description |
|---|---|
| 🏠 Project Overview | Project summary, KPI metrics, workflow steps |
| 📂 Dataset | Dataset shape, columns, sample data, missing values |
| 📊 EDA Visualizations | Rating distribution, sentiment distribution, word frequency, word cloud |
| 🤖 Model Performance | Accuracy comparison table and chart across all 3 models |
| 🧠 Live Prediction | Enter any review text and get an instant sentiment prediction |

---

## 📸 Dashboard Screenshots
## 📸 Dashboard Screenshots

### Project Overview
![Project Overview](project_overview.png)

### Dataset
![Dataset](dash_dataset.png)

### EDA Visualizations
![EDA Visualizations](eda_visualization.png)

### Model Performance
![Model Performance](model_performance.png)

### Live Prediction
![Live Prediction](working.png)


## 🚀 How to Run

1. Clone/download the project files
2. Install required libraries:
   ```bash
   pip install streamlit pandas numpy matplotlib seaborn joblib wordcloud scikit-learn openpyxl
   ```
3. Make sure the following files are in the same folder:
   - `deployment.py`
   - `Dataset.xlsx`
   - `sentiment_model.pkl`
   - `tfidf_vectorizer.pkl`
4. Run the Streamlit app:
   ```bash
   streamlit run deployment.py
   ```
5. The dashboard will open in your browser at `http://localhost:8501`

---

## 📁 Project Structure

```
├── deployment.py            # Streamlit dashboard application
├── Dataset.xlsx              # Customer review dataset
├── sentiment_model.pkl       # Trained Logistic Regression model
├── tfidf_vectorizer.pkl      # Fitted TF-IDF vectorizer
└── README.md                 # Project documentation
```

---

## 🔍 Key Insights

- Positive reviews dominate the dataset, reflecting overall customer satisfaction
- Battery, camera, quality, and price are the most discussed topics in reviews
- Most reviews contain between 20–60 words
- The **Neutral** class is the hardest to classify due to limited samples and overlapping language with Positive/Negative reviews

---

## 🔮 Future Improvements

- Balance the Neutral class with more samples or class weighting
- Experiment with Word2Vec/embedding-based models for improved accuracy
- Add bigram/trigram features to capture phrases like "not good"
- Try deep learning models (LSTM, BERT) for higher accuracy

---

## 👤 Author

Jidhin N S

---

*Built using Python, Scikit-learn, and Streamlit | NLP + Machine Learning Project*
