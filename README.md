# The LLAMA of Wall Street: Reddit Stock Sentiment with an LLM

Team project for the Big Data Laboratory course, Bologna Business School (2026).

We built a pipeline that reads Reddit comments, uses a large language model to find which stocks each comment talks about and how positive or negative it is, and turns the results into a daily sentiment signal per stock ticker. We also built a small LLM agent so that someone who does not code can run the job on the Leonardo supercomputer (CINECA) by asking in plain English.

## Data

About 102,000 Reddit comments from r/news and r/technews (January 2024 to April 2025). In this notebook run we processed a sample of 1,000 comments. The SLURM agent below is meant for running the same job on the full dataset.

## How the pipeline works

1. **Model:** Mistral-Small-3.2-24B-Instruct, served with vLLM on Leonardo and called through LangChain (OpenAI-compatible API).
2. **One call per comment:** a single structured-output request returns both the tickers mentioned and a 5-level sentiment label. The output schema is defined with Pydantic, so the results are validated and need no regex parsing.
3. **Scoring:** very positive = +2, positive = +1, neutral = 0, negative = -1, very negative = -2.
4. **Speed and reliability:** 8 parallel workers (ThreadPoolExecutor) and one retry for failed requests.
5. **Aggregation:** comments with no ticker are dropped, comments with several tickers are split into one row per ticker, and we compute the daily mean, min, max, standard deviation and count per ticker.
6. **Charts:** a daily sentiment trend chart for each main ticker, plus an overall summary chart.

## SLURM agent

An LLM agent built with LangChain tool calling. It can submit the job (`sbatch`), check its status (`squeue` / `sacct`), cancel it (only after asking the user), list recent jobs and fetch the results back. On Leonardo it runs the real SLURM commands; locally it simulates them so the agent loop can be tested without a cluster.

## Files

| File | Description |
| :--- | :--- |
| `notebook.ipynb` | Full pipeline: data loading, LLM calls, aggregation, charts and the SLURM agent |
| `presentation.html` | Final presentation slides |
| `reddit_comments_tail.csv` | Subset of the raw Reddit comments (last 51,974 rows) |
| `results_raw.csv` | LLM output for the 1,000 processed comments (tickers, sentiment label, score) |
| `results_daily_sentiment.csv` | Daily sentiment statistics per ticker |

## Results

![Summary sentiment bar chart](summary_sentiment_bar.png)

### Tesla (TSLA)
![TSLA sentiment trend](TSLA_sentiment.png)

### Boeing (BA)
![BA sentiment trend](BA_sentiment.png)

### Amazon (AMZN)
![AMZN sentiment trend](AMZN_sentiment.png)

### Microsoft (MSFT)
![MSFT sentiment trend](MSFT_sentiment.png)

## Tech stack

Python, pandas, LangChain, Pydantic, vLLM, Mistral-Small-3.2-24B-Instruct, SLURM, Leonardo (CINECA), Matplotlib

## Team

Ece Selin Kavakli, Tin Asavasapphavat, Ahmed Mahmoud, Vinicio Zanon Santon
