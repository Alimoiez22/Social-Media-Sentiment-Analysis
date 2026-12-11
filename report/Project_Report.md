# Social Media Sentiment Analysis

Positive or negative? Classifying 1.6 million tweets

**Ali Moiez** | Natural language processing project, 2025

[Download as PDF](Project_Report.pdf) | [Repository](https://github.com/Alimoiez22/Social-Media-Sentiment-Analysis)

I trained a model to tell positive tweets from negative ones. It is right 77.4% of the time on 480,000 tweets it had not seen.

| 1.6 M | 77.4% | 50% | 480,000 |
|---|---|---|---|
| labelled tweets | accuracy | from always guessing one class | test tweets |

## The problem

Reading thousands of posts by hand to judge opinion is slow.

## Results

| Class | Precision | Recall | F1 | Tweets |
|---|---:|---:|---:|---:|
| Negative | 0.79 | 0.75 | 0.77 | 240,000 |
| Positive | 0.76 | 0.80 | 0.78 | 240,000 |
| **Accuracy** | | | **0.774** | 480,000 |

The model is logistic regression on 5,000 TF-IDF words. It is fast at this size and easy to explain.

## Charts

![Most common words in positive tweets](../images/positive-words.png)

*Most common words in positive tweets*

## Data

The public Sentiment140 dataset of tweets from 2009: 800,000 positive and 800,000 negative.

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

## Problems found and how they were handled

| Problem | How it showed up | Solution |
|---|---|---|
| The first tweet became the header | The file has no header row, so selecting columns failed | Read it with `header=None` and named the columns |
| Missing label column | Training failed because `Sentiment` did not exist | Mapped the file's codes: 0 is negative, 4 is positive |
| Encoding | The file is not UTF-8 | Read it as `latin-1` |
| Cleaning removes meaning | "not" is a stop word, and "don't" becomes "dont", so negation is lost | Not solved. Keeping negations is the first thing I would try |
| Leftover junk words | "amp", from the HTML code for &, is one of the biggest words in both clouds | Not solved. Decode HTML before cleaning |
| A small leak | TF-IDF was fitted on all tweets before the split | Not solved. Fit it on the training part only |
| Misleading timeline | The chart over time follows how the tweets were collected in 2009, not real changes in mood | Do not read trends from it |

## Limits

- Tweets from 2009, with no neutral class.
- Cleaning removes negation, such as the word "not".
- TF-IDF was fitted before the split, which is a small leak.
- The older PDF report's claim of more than 80% accuracy is not supported by the notebook.

## How this was built

This is a 2025 learning project. Its README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in the repository.

---

Report drafted in December 2026 with an AI assistant (Claude) from this repository's documentation and result files.
