<h1 align="center">⭐ Customer Sentiment Analysis (With Star Ratings)</h1>
<p align="center"><b>Hybrid sentiment analysis pipeline combining NLTK VADER text polarity scores and 1–5 star ratings across 1,363 customer reviews using Python, Pandas, and Matplotlib.</b></p>

## 📌 Project Overview
This project analyzes **1,363 customer reviews** by combining Natural Language Processing (**NLTK VADER** `SentimentIntensityAnalyzer` compound scores) with numeric **Star Ratings** (`1` to `5`) rather than relying on text alone. Because customers sometimes write negative comments with a `3`-star rating or positive comments with lower ratings, combining both signals classifies feedback into nuanced categories (`Positive`, `Negative`, `Mixed Positive`, `Mixed Negative`, `Neutral`), score buckets, and actionable business insights.

## 📊 Dataset & Generated Files
* **Dataset Generated & Processed:** `1,363` review rows (`ReviewID`, `CustomerID`, `ProductID`, `ReviewDate`, `Rating`, `ReviewText`) saved to `customer_reviews.xlsx` and exported with enriched analytics columns (`SentimentScore`, `SentimentCategory`, `SentimentBucket`, `ReviewWordCount`) to `final_processed_reviews.xlsx`.
* **Sentiment Score Buckets (`SentimentBucket`):**
  * `0.5 to 1.0` (Strongly Positive)
  * `0.0 to 0.49` (Mildly Positive)
  * `-0.49 to 0.0` (Mildly Negative)
  * `-1.0 to -0.5` (Strongly Negative)

## 🔄 Project Workflow
1. **Dataset Generation & Loading:** Generate and load `1,363` customer reviews (`customer_reviews.xlsx`) with `pandas`.
2. **VADER NLP Setup & Scoring:** Download NLTK `vader_lexicon`, initialize `SentimentIntensityAnalyzer`, and compute compound polarity scores (`SentimentScore`).
3. **Hybrid Category Matrix (`SentimentCategory`):** Combine VADER `SentimentScore` and `Rating` (`1–5`) to classify reviews into `Positive`, `Negative`, `Mixed Positive`, `Mixed Negative`, and `Neutral`.
4. **Sentiment Bucketing:** Group numeric compound scores into `SentimentBucket` ranges.
5. **Visualizations:** Plot a **Bar Chart** of sentiment category distribution and a **Pie Chart** showing percentage share of sentiments.
6. **Critical Customer Filtering:** Identify urgent support cases (`Rating <= 2` and `SentimentScore < -0.1`) — **269 critical reviews** flagged out of `1,363`.
7. **Business Insights & Word Count Analysis:** Aggregate `TotalReviews`, `AvgRating`, `AvgSentimentScore`, and `ReviewWordCount` by `SentimentCategory`, and export results to `final_processed_reviews.xlsx`.

## 📈 Key Results Summary (`1,363` Reviews)
### Category Breakdown & Business Insights
| Sentiment Category | Total Reviews | Avg Rating | Avg Sentiment Score | Avg Word Count |
|---|---|---|---|---|
| **Negative** | `551` | `1.53` | `-0.1707` | `4.71` |
| **Positive** | `547` | `4.74` | `+0.3961` | `5.02` |
| **Mixed Positive** | `149` | `3.00` | `+0.2382` | `6.00` |
| **Mixed Negative** | `116` | `3.00` | `-0.3089` | `4.00` |

* **Critical Escalations (`Rating <= 2` & `SentimentScore < -0.1`):** `269` out of `1,363` reviews flagged for urgent follow-up.

## 🛠️ Tech Stack
`Python` · `Pandas` · `NLTK (VADER)` · `Matplotlib` · `OpenPyXL / Excel (.xlsx)` · `Jupyter Notebook`

## 🚀 How to Run
```bash
pip install pandas openpyxl nltk matplotlib jupyter
jupyter notebook
