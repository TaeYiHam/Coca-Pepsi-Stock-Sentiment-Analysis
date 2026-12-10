# Coca-Cola vs. Pepsi: Stock Price and Sentiment

A Fall 2025 team project. We compared public sentiment about Coca-Cola and Pepsi on Reddit and Twitter with their stock prices from Yahoo Finance.

I wrote the sentiment scripts and the two Streamlit dashboards (`Andrew_work/`). Jason Jeong did the stock analysis, predictions, and final report (`Jason_work/`).

## Running it

```
pip install -r requirements.txt
```

The scripts in `Andrew_work/sentiment_script` run in this order for each brand: the Reddit script, the Twitter script, then the data script. The last one writes `coca_cola_sentiment_data.csv` or `pepsi_sentiment_data.csv`, which the dashboards read.

```
streamlit run Andrew_work/dashboards/coca_cola_dashboard.py
streamlit run Andrew_work/dashboards/pepsi_dashboard.py
```

## About the data

The raw Reddit and Twitter files are not in this repository because they contain post and author IDs. To rerun the sentiment scripts you would need your own files in `Andrew_work/data/` with the names the scripts expect. Sentiment is scored with NLTK's VADER, which downloads itself the first time. No API keys are needed.

The dashboards average sentiment by day before comparing it with the daily stock price. This is exploratory work. It is not investment advice and the stock predictions are not validated.
