# Ken Cheng

I study computer science at Columbia (Class of 2028) and work on ML infrastructure. At Amazon, I built a service that traces dependencies between forecasting models. At Columbia’s Creative Machines Lab, I study how to detect misleading answers from language models.

[Website](https://kencheng.me) · [Publications](https://scholar.google.com/citations?user=BqzD0KkAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/kenchengkc/) · [Email](mailto:kc3843@columbia.edu)

## Selected projects

- **[Revision Index](https://github.com/kenchengkc/temporal-correctness)** · Rust, Python

  Which documents could a retriever have seen when a question was asked? I built an [interval tree](https://github.com/kenchengkc/temporal-correctness/blob/main/src/retrieval.rs) for exact historical search. Across seven scikit-learn releases, matching document IDs alone credited 296 hits from the wrong revision.

- **[MLflow trace archival](https://github.com/kenchengkc/mlflow-trace-archive-bench)** · PostgreSQL, Python

  I tested three queries for finding the next 100 traces to archive. With 95% of eligible traces archived, a bounded probe was fastest when the oldest traces were archived first. A global scan was fastest when archives were scattered. I also [proposed writing both archive tags in one SQL statement](https://github.com/mlflow/mlflow/pull/28241).

- **[Quantiv](https://github.com/kenchengkc/quantiv)** · Python, TypeScript, LightGBM

  I forecast the size of stock moves around earnings and [publish forecasts before announcements](https://usequantiv.com/validation). In a historical replay of 130,236 forecasts, calibrating the benchmarks narrowed the model’s mean absolute error advantage from 17.70% to 4.62%.

- **[Aster](https://github.com/kenchengkc/aster-hpo)** · Python, C++, CUDA

  I built a parallel optimizer for simulations. It compares hedges on the same price paths, drops weaker candidates early and tests the winner on fresh paths. [CPU and GPU measurements](https://github.com/kenchengkc/aster-hpo/tree/main/docs/evidence/cuda-launch-2026-11-04)
