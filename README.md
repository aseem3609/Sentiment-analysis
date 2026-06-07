# Sentiment Analysis & Movie Recommendation

Hi! This is a project I built while learning NLP. The idea was to take movie
reviews and tweets, figure out whether the text feels positive or negative, and then build
a simple movie recommender on top of it.


## What's inside

- Positive / negative sentiment on IMDB movie reviews
- Multi-class sentiment on Twitter data
- A movie recommender built with clustering
- An "explain the prediction" view for the Logistic Regression model

## How I structured the code

I tried to keep things clean and reusable as I built it:

- Wrote a small `build_review_df()` helper so I wasn't repeating the dataset-loading code
- Pulled the config into a few variables at the top: `DATA_DIR`, `MODELS_DIR`,
  `REPORTS_DIR`, `RANDOM_STATE`
- Made file loading UTF-8 safe
- Made unreadable files print a warning instead of crashing the whole run

## Explaining the predictions

This was the part I had the most fun building. For the Logistic Regression model I added a
way to break down *why* a review got the score it did.

Since Logistic Regression is linear, each word's effect is just:

```text
contribution = frequency × model coefficient
```

So for any review you can see:

- the model's intercept
- which words pushed it positive
- which words pushed it negative
- the final score and the predicted probability

I also render the review text with highlighting — green words helped the positive side,
red words pulled it down. Because the model is linear, these aren't guesses; they come
straight from the learned weights.

## Models I tried

**Classic ML**

- Logistic Regression
- Random Forest

**Deep learning**

- RNN
- AvgNet
- CNN

## The recommender

The recommendation side pulls movie info from OMDb and groups movies using their genres
and ratings. I tried a few clustering methods to compare:

- K-Means
- Agglomerative Clustering
- DBSCAN

## Getting it running

Make a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install what you need:

```powershell
pip install scikit-learn pandas numpy matplotlib beautifulsoup4 wordcloud nltk joblib pydotplus
```

## Getting the data

The IMDB reviews dataset is too big to keep in the repo, so you'll need to grab it
yourself from:

https://ai.stanford.edu/~amaas/data/sentiment/

Then unzip it into:

```text
data/aclImdb/
```

## How the repo is laid out

```text
├── data
├── models
├── notebooks
│   ├── sentiment_prediction
│   ├── recommendation
│   └── visualization_notebooks
├── reports
└── README.md
```

## Where this might go next

A few things I'd like to come back to: comparing the deep learning models more carefully,
extending the explanation view to the other models, and improving the recommender with
more metadata.