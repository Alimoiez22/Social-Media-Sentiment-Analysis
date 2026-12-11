# Social Media Sentiment Analysis

**[Project report (PDF)](report/Project_Report.pdf)** · [read it on GitHub](report/Project_Report.md)

Classifying tweets as positive or negative, using 1.6 million labelled tweets from 2009, TF-IDF and logistic regression.

**Result: 77.4% accuracy** on 480,000 tweets the model had not seen.

## Results

| Class | Precision | Recall | F1 | Tweets |
|---|---:|---:|---:|---:|
| Negative | 0.79 | 0.75 | 0.77 | 240,000 |
| Positive | 0.76 | 0.80 | 0.78 | 240,000 |
| **Accuracy** | | | **0.774** | 480,000 |

The classes are balanced, so always guessing one class would score 50%.

| Positive tweets | Negative tweets |
|---|---|
| ![Common words in positive tweets](images/positive-words.png) | ![Common words in negative tweets](images/negative-words.png) |

## Tools

| Tool | What I used it for |
|---|---|
| Python, pandas | Loading and cleaning 1.6 million rows |
| NLTK | Stop words and lemmatization |
| scikit-learn | TF-IDF features, logistic regression, metrics |
| WordCloud, Matplotlib, Seaborn | Charts |
| joblib | Saving the trained model |
| Google Colab | Running the notebook |

## How I built it

1. **Loaded the data:** 800,000 negative and 800,000 positive tweets. The file has no neutral ones.
2. **Cleaned the text:** lowercase, links and symbols removed, stop words dropped, words reduced to their base form.
3. **Turned text into numbers** with TF-IDF, keeping 5,000 words.
4. **Split the data** 70/30, stratified by class.
5. **Trained logistic regression.** It is fast at this size and easy to explain.
6. **Evaluated** and drew word clouds and a timeline.

## Problems found and how I solved them

| Problem | How it showed up | Solution |
|---|---|---|
| The first tweet became the header | The file has no header row, so selecting columns failed | Read it with `header=None` and named the columns |
| Missing label column | Training failed because `Sentiment` did not exist | Mapped the file's codes: 0 is negative, 4 is positive |
| Encoding | The file is not UTF-8 | Read it as `latin-1` |
| Cleaning removes meaning | "not" is a stop word, and "don't" becomes "dont", so negation is lost | Not solved. Keeping negations is the first thing I would try |
| Leftover junk words | "amp", from the HTML code for &, is one of the biggest words in both clouds | Not solved. Decode HTML before cleaning |
| A small leak | TF-IDF was fitted on all tweets before the split | Not solved. Fit it on the training part only |
| Misleading timeline | The [chart over time](images/tweets-over-time.png) follows how the tweets were collected in 2009, not real changes in mood | Do not read trends from it |

The [PDF report](Social_Media_Sentiment_Analysis_Report.pdf) mentions other models and accuracy above 80%. The notebook does not support that. The table above is the correct result.

## Run it

The dataset is [Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140), which is too large to include. Open the [notebook](Social_Media_Sentiment_Analysis.ipynb) in Google Colab and upload `training.1600000.processed.noemoticon.csv` when asked.

## About this page

This is a 2025 learning project. The README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in this repository.
