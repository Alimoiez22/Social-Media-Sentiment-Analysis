# Task 4 — Social Media Sentiment Analysis  


---

## 1. Objective  
Measure public sentiment (Positive / Negative / Neutral) for a brand or product using NLP techniques, and translate the findings into actionable marketing insights.  

---

## 2. Methodology  

### Data & Tools  
- **Python Libraries:** pandas, scikit-learn, NLTK, Matplotlib, WordCloud  
- **Model:** TF-IDF + Logistic Regression (baseline sentiment classifier)  

### Preprocessing  
- Converted all text to lowercase  
- Removed URLs, special characters, and punctuation  
- Removed stopwords  
- Applied lemmatization  
- Created `clean_text` field for modeling  

### Labeling  
- Mapped dataset polarity values:  
  - `0` → Negative  
  - `2` → Neutral  
  - `4` → Positive  
- Stored as `Sentiment` column  

### Modeling  
- Train/Test Split: 70% train / 30% test (stratified sampling)  
- Features: TF-IDF vectorization (max_features=5,000)  
- Classifier: Logistic Regression (max_iter=1000)  

---

## 3. Results (Model Performance)  
- **Accuracy:** 77.40%  
- **F1-score (overall):** 79.00%  

**Class distribution (from dataset):**  
- **Positive:** 800,000  
- **Negative:** 800,000  

---

## 4. Exploratory Insights  
- **Sentiment Distribution:** Provides a quick overview of how people feel about the brand/product.  
- **Word Clouds:** Show most common positive vs negative keywords, helping identify drivers of satisfaction or dissatisfaction.  
- **Time Series:** Reveals sentiment spikes linked to campaigns, product launches, or issues.  

---

## 5. Business Implications  
- **Brand Monitoring:** Track how sentiment shifts during product launches or crises.  
- **Marketing Strategy:** Use positive drivers for campaigns; address recurring negative themes to improve brand image.  
- **Customer Support:** Identify common pain points from negative tweets for proactive support.  

---

## ✅ Deliverables for Portfolio  
- Notebook: `Task4_SentimentAnalysis.ipynb`  
- Report: `Task4_Sentiment_Report.md`  
- Visuals: Word Clouds, Sentiment Distribution Chart, Time Trend  
