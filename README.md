# 📈 Reddit Sentiment vs Stock Price — NLP & Financial Analysis

> An end-to-end NLP pipeline that analyses sentiment from WallStreetBets Reddit posts and correlates it with GameStop (GME) stock price movements during the January 2021 short squeeze.

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

**[Notebook](sentiment_analysis.ipynb)**

---

## Table of contents

- [Project overview](#project-overview)
- [Key results](#key-results)
- [Dataset](#dataset)
- [Project structure](#project-structure)
- [Methodology](#methodology)
- [Key findings](#key-findings)
- [How to run locally](#how-to-run-locally)
- [Limitations and future work](#limitations-and-future-work)
- [Acknowledgements](#acknowledgements)

---

## Project overview

In January 2021, the WallStreetBets subreddit coordinated one of the most dramatic retail investor events in history — driving GameStop's stock price from $19 to nearly $500 in two weeks. This project analyses 50,000 real Reddit posts from that period using two NLP sentiment models (VADER and FinBERT), and investigates whether social media sentiment can predict next-day stock price movements.

The honest finding — a weak lagged correlation of 0.049 — is itself a valuable result. It demonstrates that while sentiment and price move together in aggregate, Reddit alone is an insufficient predictor of short-term price movements, consistent with the efficient market hypothesis.

---

## Key results

| Metric | Value |
|---|---|
| Reddit posts analysed | 50,000 |
| Period covered | January–February 2021 |
| VADER mean sentiment | +0.15 (slightly positive) |
| FinBERT mean sentiment | -0.08 (slightly negative) |
| Same-day correlation | -0.021 |
| Lagged correlation (sentiment → next day price) | +0.049 |

> The weak lagged correlation confirms that Reddit sentiment is a noisy signal — stock prices are driven by many factors simultaneously, and social media is just one of them.

---

## Dataset

### Sources

| Dataset | Source | Rows | Licence |
|---|---|---|---|
| WallStreetBets Reddit posts | [Kaggle — thomaskonstantin](https://www.kaggle.com/code/thomaskonstantin/reddit-wallstreetbets-posts-sentiment-analysis) | 50,000 | Public |
| GME stock price data | Yahoo Finance / manual | 29 trading days | Public |

### Key columns used

| Column | Description |
|---|---|
| `title` | Post title — primary text for sentiment analysis |
| `body` | Post body — combined with title for full text |
| `score` | Reddit upvote count — proxy for community amplification |
| `timestamp` | Post datetime — used to aggregate daily sentiment |

---

## Project structure

```
reddit-sentiment-stock/
│
├── sentiment_analysis.ipynb    # Full pipeline: EDA, VADER, FinBERT, correlation analysis
├── GME.csv                     # GME daily price data (Jan–Feb 2021)
├── .gitignore
└── README.md
```

> The Reddit CSV is excluded from the repository due to file size. Download from Kaggle — see instructions below.

---

## Methodology

### 1. Data preparation

50,000 WallStreetBets posts were loaded from Kaggle. The `title` and `body` columns were combined into a single `text` field. Posts with missing text were filled with empty strings. Timestamps were parsed to datetime and posts were sorted chronologically.

### 2. VADER sentiment analysis

VADER (Valence Aware Dictionary and sEntiment Reasoner) was applied to all 50,000 posts. VADER is a rule-based model built for social media text — it handles capitalisation, punctuation, and emojis.

**Limitation identified**: A large spike at compound score = 0.0 was observed, caused by WallStreetBets-specific slang ("diamond hands", "to the moon", "tendies") that VADER does not recognise and scores as neutral.

### 3. FinBERT sentiment analysis

FinBERT (a BERT model fine-tuned on financial text) was applied to a 500-post sample. Unlike VADER, FinBERT reads full sentence context rather than matching individual words against a dictionary.

**Key difference**: FinBERT mean sentiment (-0.08) was more conservative than VADER (+0.15), reflecting its deeper understanding of financial language nuance.

### 4. Correlation analysis

Daily average sentiment scores were merged with GME daily percentage price changes. Two correlations were computed:
- **Same-day**: sentiment on day X vs price change on day X → -0.021
- **Lagged**: sentiment on day X vs price change on day X+1 → +0.049

The lagged correlation is theoretically more appropriate — social media sentiment posted during the day would affect trading decisions the following day.

---

## Key findings

**VADER and FinBERT disagree on overall sentiment** — VADER scores WallStreetBets as slightly positive (+0.15) while FinBERT scores it as slightly negative (-0.08). This disagreement highlights the importance of model selection in NLP projects — different architectures capture different aspects of language.

**Reddit sentiment is a weak predictor of next-day price movements** — a lagged correlation of 0.049 is statistically negligible. This is consistent with the efficient market hypothesis: if Reddit sentiment were a reliable predictor, sophisticated traders would exploit it until the signal disappeared.

**The GameStop squeeze was driven by coordination, not sentiment alone** — the most dramatic price movements occurred when Robinhood halted trading on January 28th, a structural market event that no sentiment model could predict.

**Pump-and-dump risk** — coordinated positive posting to artificially inflate a stock price is a known manipulation tactic on WallStreetBets. Any sentiment-based trading strategy must account for this risk.

---

## How to run locally

### Prerequisites

- Python 3.10+
- Anaconda recommended

### 1. Clone the repo

```bash
git clone https://github.com/emmanuellabinjo/reddit-sentiment-stock.git
cd reddit-sentiment-stock
```

### 2. Install dependencies

```bash
conda install -c conda-forge vadersentiment
pip install torch transformers
```

### 3. Download the Reddit data

Go to [Kaggle — WallStreetBets Posts](https://www.kaggle.com/code/thomaskonstantin/reddit-wallstreetbets-posts-sentiment-analysis) and download `reddit_wsb.csv`. Save it in the project folder.

### 4. Run the notebook

Open `sentiment_analysis.ipynb` and run all cells in order.

---

## Limitations and future work

### Current limitations

- **Small stock sample**: Only GME was analysed. A robust study would cover multiple tickers over a longer period.
- **FinBERT on sample only**: FinBERT was run on 500 posts due to computational cost. Running on all 50,000 would give more reliable results.
- **No volume weighting**: All posts were treated equally. High-score posts (thousands of upvotes) should carry more weight than low-score ones.
- **Confounding factors**: The GME squeeze was driven by Robinhood trading halts and hedge fund short positions — structural factors that dwarf any Reddit sentiment signal.

### Planned improvements

- [ ] Extend to multiple UK LSE-listed stocks (HSBA, LLOY, BATS)
- [ ] Weight sentiment by post score (upvotes) for stronger signal
- [ ] Run FinBERT on full dataset using batched inference
- [ ] Add named entity recognition to automatically extract ticker mentions
- [ ] Build an interactive Plotly dashboard showing sentiment vs price in real time

---

## Acknowledgements

- [VADER](https://github.com/cjhutto/vaderSentiment) by C.J. Hutto for the sentiment analysis library
- [FinBERT](https://huggingface.co/ProsusAI/finbert) by ProsusAI for the financial sentiment model
- [Kaggle dataset](https://www.kaggle.com/code/thomaskonstantin/reddit-wallstreetbets-posts-sentiment-analysis) by Thomas Konstantin

---

## Licence

This project is licensed under the MIT Licence.

---

*Built as part of a data science portfolio. Questions or suggestions? Open an issue or connect on [LinkedIn](https://linkedin.com/in/emmanuel-labinjo).*