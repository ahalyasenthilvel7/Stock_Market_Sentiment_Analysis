# **Stock Market Sentiment Analysis Using Generative AI and NLP**

## **Project Overview**

This project focuses on analyzing **financial news articles** and classifying them into **Negative, Neutral, or Positive** sentiment categories.

The main objective is to use **Natural Language Processing (NLP), Word Embeddings, Sentence Transformers, and Neural Networks** to understand the sentiment of stock-related news and provide useful insights for financial analysis and investment decision-making.

## **Problem Statement**

Stock prices can be influenced by financial performance, business activities, innovations, partnerships, public opinion, and financial news. Since a large amount of financial news is generated every day, manually analyzing all the information is difficult.

This project develops an **AI-based sentiment analysis system** that automatically analyzes stock-related news and identifies its sentiment.

## **Objectives**

* Analyze stock market news using **NLP techniques**.
* Classify financial news into **Negative, Neutral, and Positive** sentiment.
* Convert textual news into numerical representations using different **embedding techniques**.
* Compare **Word2Vec** and **Sentence Transformer** embeddings.
* Compare **Random Forest** and **Neural Network** classification models.
* Select the best-performing model based on **Accuracy, Precision, Recall, and F1-score**.
* Predict the sentiment of both **dataset news and unseen financial news**.

## **Dataset**

The dataset contains **349 stock market records and 8 columns**.

### **Features**

* `Date` – Date on which the news was released.
* `News` – Financial news article.
* `Open` – Opening stock price.
* `High` – Highest stock price during the day.
* `Low` – Lowest stock price during the day.
* `Close` – Closing stock price.
* `Volume` – Number of shares traded.
* `Label` – Sentiment of the news.

### **Sentiment Labels**

* `-1` → **Negative**
* `0` → **Neutral**
* `1` → **Positive**

## **Project Workflow**

**Data Collection → Data Cleaning → Exploratory Data Analysis → Text Preprocessing → Text Embedding → Model Training → Model Evaluation → Model Comparison → Final Model Selection → Sentiment Prediction**

## **Data Preprocessing**

* Checked the dataset structure and data types.
* Checked for missing values.
* Checked and removed duplicate records.
* Performed exploratory data analysis.
* Analyzed news length and sentiment distribution.
* Split the dataset into **80% training and 20% testing data**.
* Converted text into numerical embeddings for machine learning models.

## **Embedding Techniques**

### **1. Word2Vec**

Word2Vec was used as a baseline embedding technique to convert individual words into numerical vectors and represent financial news using averaged word embeddings.

### **2. BAAI/bge-base-en-v1.5**

A Transformer-based sentence embedding model was used to generate **768-dimensional contextual embeddings** that capture the semantic meaning of financial news.

### **3. all-MiniLM-L6-v2**

The **Sentence Transformer `all-MiniLM-L6-v2`** was used to generate sentence-level embeddings that capture the semantic meaning and context of financial news.

## **Machine Learning Models**

The following combinations were evaluated:

* **Word2Vec + Random Forest**
* **Word2Vec + Neural Network**
* **BAAI/bge-base-en-v1.5 + Random Forest**
* **BAAI/bge-base-en-v1.5 + Neural Network**
* **all-MiniLM-L6-v2 + Random Forest**
* **all-MiniLM-L6-v2 + Neural Network**

## **Model Evaluation**

Models were evaluated using:

* **Accuracy**
* **Precision**
* **Recall**
* **F1-Score**
* **Confusion Matrix**

These metrics were used to compare the training and testing performance of each model and identify overfitting or poor generalization.

## **Final Model**

### **Sentence Transformer (all-MiniLM-L6-v2) + Neural Network**

The **all-MiniLM-L6-v2 + Neural Network** model was selected as the final model because it provided the best balance between training and testing performance.

The final model achieved approximately:

* **Accuracy:** 90.68%
* **Precision:** 90.71%
* **Recall:** 90.68%
* **F1-Score:** 90.69%

The model was also tested on **unseen financial news** to demonstrate its ability to predict sentiment on new text.

## **Technologies Used**

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Gensim**
* **Word2Vec**
* **Sentence Transformers**
* **BAAI/bge-base-en-v1.5**
* **all-MiniLM-L6-v2**
* **Scikit-learn**
* **TensorFlow**
* **Keras**
* **Random Forest**
* **Neural Networks**

## **Key Findings**

* **Word2Vec + Random Forest** showed relatively poor sentiment classification performance.
* **Sentence Transformer embeddings** captured the semantic meaning of financial news better than Word2Vec.
* **Neural Networks** performed better than Random Forest for the final embedding-based classification.
* **MiniLM + Random Forest** showed signs of overfitting.
* **all-MiniLM-L6-v2 + Neural Network** provided the best overall balance between performance and generalization.
* The final model can classify financial news into **Negative, Neutral, and Positive** sentiments.

## **Future Improvements**

* Increase the size of the dataset to improve model generalization.
* Use a more balanced dataset across sentiment classes.
* Integrate **real-time financial news** for live sentiment analysis.
* Include social media data such as **Twitter/X and Reddit**.
* Explore larger and more advanced Transformer-based models.
* Develop a real-time dashboard for financial sentiment monitoring.
