<p align="center">
  <img src="banner.svg" width="100%" alt="Sentiment Analysis — VADER NLP pipeline for customer reviews" />
</p>

# Sentiment Analysis

An NLP project that scores customer reviews as **positive**, **neutral** or **negative** using VADER, then turns the results into clean summary workbooks for analysis.

## How it works

1. Load reviews from `customer_reviews.xlsx`
2. Clean and prepare the review text
3. Score each review with NLTK's VADER sentiment analyzer
4. Label and aggregate the results
5. Export processed reviews and customer-level insights to Excel

## Files

| File | Description |
|---|---|
| `Sentiment Analysis.ipynb` | Main notebook |
| `customer_reviews.xlsx` | Input reviews |
| `final_processed_reviews.xlsx` | Reviews with sentiment scores and labels |
| `final_customer_insights.xlsx` | Aggregated insights per customer |

## Requirements

```bash
pip install pandas nltk matplotlib openpyxl jupyter
```

## Run

```bash
jupyter notebook "Sentiment Analysis.ipynb"
```

## Author

**Muhammad Adil** — AI & Data Science, SZABIST ZABTech, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/) · [Email](mailto:adilkhattak42201@gmail.com)
