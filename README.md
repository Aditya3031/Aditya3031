### Hi, I'm Aditya 👋

I build machine-learning systems end to end: from messy public data to a model that is evaluated honestly, served behind an API, and kept up to date automatically. I'm looking for ML / data / software engineering roles in Japan.

#### Projects

| Project | What it shows |
|---|---|
| **[Tokyo Electricity Demand Forecast](https://github.com/Aditya3031/tokyo-power-demand-forecast)** · [live dashboard](https://aditya3031.github.io/tokyo-power-demand-forecast/) | Day-ahead hourly demand forecasting for the TEPCO area. LightGBM with conformally calibrated intervals, a 24-month walk-forward backtest that uses *forecast* weather (2.85% MAPE, 67% better than naive), and a pipeline that retrains and republishes itself every day with GitHub Actions. |
| **[Anime Recommender](https://github.com/Aditya3031/anime-recommender)** · [live demo](https://aditya3031.github.io/anime-recommender/) | A two-stage recommender trained on 8.3M ratings: EASE and Item-KNN retrieval, then LightGBM LambdaRank re-ranking (+6.7% recall@20 over the best single model). It also has a content model for cold-start titles (recall@10 0.36 vs 0.05 random) and a demo that runs entirely in the browser. |
| **[F1 AI Race Engineer](https://github.com/Aditya3031/f1-ai-race-engineer)** | Learning-to-rank race forecasts (74% of 2026 winners called, walk-forward), tyre-degradation models feeding a pit-strategy optimizer, and telemetry duels. FastAPI + SQLite backend with retries, caching and snapshot fallback; Next.js dashboard. |
| **[Japanese News Topic Classifier](https://github.com/Aditya3031/japanese-news-classifier)** | ニュース記事トピック分類. Character n-grams vs MeCab tokens, a publisher-leakage analysis that explains part of the usual 96% score, and per-prediction explanations served through FastAPI. |
| **[Protein Localisation from Microscopy](https://github.com/Aditya3031/cell-image-classification)** | How much labelled data do you need? Hand-crafted features vs fine-tuned ResNet-18 vs frozen DINOv2 on Human Protein Atlas images, with gene-level splits and Grad-CAM. |
| **[MENTOR-OS](https://github.com/Aditya3031/mentor-os)** | A study app in a retro-OS interface: Gemini-generated quizzes from your notes, SM-2 spaced repetition, a streaming AI tutor, and procedurally synthesized focus soundscapes. Next.js + TypeScript. |

#### Tools

Python · pandas · scikit-learn · LightGBM · PyTorch · FastAPI · SQL · TypeScript · Next.js · React · Docker · GitHub Actions

#### What I care about

- **Honest evaluation:** walk-forward backtests, group-aware splits, leakage tests, baselines in every table.
- **Shipping:** every project runs, is tested in CI, and says what it can't do.
