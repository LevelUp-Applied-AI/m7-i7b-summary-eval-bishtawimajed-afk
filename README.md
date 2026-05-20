# Module 7 Week B — Integration Task: Summarization & Integrated Evaluation Report

This is the starter repo for the Module 7 Week B Integration Task. **The integrated evaluation report you produce here is the M7 deliverable.**

The full integration guide is at <a href="https://levelup-applied-ai.github.io/aispire-14005-pages/modules/module-7/496c1c2b" target="_blank">the integration guide page</a> — read it first.

## Quick start

```bash
pip install -r requirements.txt
make summarize    # runs full pipeline; first run downloads ~250 MB

```

The first call to `pipeline("summarization", ...)` downloads the model. Plan ~3 minutes for the first run; subsequent runs use cached weights. The full evaluation on 120 articles completes in ~6–8 minutes on CPU after the model is cached.

## What you will produce

Committed:

* `summarize.py` — your implementation
* Updated `README.md` — 1–2 paragraphs documenting model id, corpus version, re-run command (this section is the template; replace it)
* `summary_predictions.csv` — 120 rows with reference, predicted, and per-summary ROUGE
* `summary_metrics.json` — aggregate ROUGE-1/2/L F1
* `integrated-evaluation-report.md` — six-section integrated report (the M7 deliverable). Includes an optional Section 7 (Challenge Extensions) for learners completing challenge tiers — see the integration's learner guide.

### Evaluation Model and System Specifications

The evaluation framework deploys the `sshleifer/distilbart-cnn-6-6` model architecture. This is a highly optimized, distilled version of the standard BART (Bidirectional and Auto-Regressive Transformers) sequence-to-sequence framework, specifically pre-trained and fine-tuned on the CNN/DailyMail dataset. It is engineered to perform abstractive and extractive text summarization, outputting concise text overviews while significantly minimizing computational latency on standard hardware.

### Corpus and Benchmarking Context

The summarization engine is evaluated against a targeted validation corpus containing 120 curated technology and digital-culture news articles extracted from Module 6 data. The corresponding ground-truth targets are loaded from the `data/tech_news_summaries_reference.csv` file, which consists of CNN editor-authored reference summaries used to benchmark the model's n-gram alignment and token-level structural retention.

### Execution and Reproducibility Command

To execute the baseline pipeline, regenerate evaluation data, and compute the aggregate ROUGE metrics from scratch, run the following orchestration command in the terminal:

```bash
python summarize.py

```

*(Note: While the workspace supports `make summarize` on Unix-based systems, direct execution via `python summarize.py` guarantees native cross-platform reproducibility on Windows environments to safely build the `summary_predictions.csv` and `summary_metrics.json` artifacts.)*

**No model file** — pre-trained model loads from Hugging Face Hub at runtime.

## Data

* `data/tech_news_articles.csv` — 1,033 tech / entertainment / digital-culture news articles, curated from glnmario/news-qa-summarization. The full pool is here for inspection and stretch use; the integration evaluates on the 120-article subset that has reference summaries.
* `data/tech_news_summaries_reference.csv` — 120 reference summaries (one per evaluated article), shipped with the curated dataset (CNN editor-authored summaries from the source dataset).
* `data/tiny_articles_smoke.csv` + `data/tiny_refs_smoke.csv` — 3-row CI smoke fixtures (articles and references in separate files, matching the real-data schema).

## Make targets

```bash
make summarize    # full pipeline against the 120-article evaluation set
make smoke        # CI-only target — 3-row fixture
make clean        # remove generated outputs

```

## Submission

Open a Pull Request from your working branch into `main`. The autograder runs `make smoke` against the 3-row fixture and validates artifact schemas. PR description requirements are in the integration guide.

---
## License

This repository is provided for educational use only. See [LICENSE](https://www.google.com/search?q=LICENSE) for terms.

You may clone and modify this repository for personal learning and practice, and reference code you wrote here in your professional portfolio. Redistribution outside this course is not permitted.