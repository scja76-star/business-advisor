# DilemmaEngine (Business Crisis Advisor)

A hybrid **deterministic-before-LLM** advisory pipeline and benchmarking suite designed to prevent arithmetic hallucinations in small-business financial triage. All financial metrics and risk flags are computed in pure Python before any language model is invoked.

**Live App:** https://business-advisor-sdtxjzdyv3fjpurfxvjesr.streamlit.app/

## Architecture & Key Modules
* **`math_guardrail.py`** — Deterministic Python engine computing gross margin, net burn rate, cash runway, and cost ratios, alongside a 3-scenario financial projection model (scaling variable COGS separately from fixed OpEx), data-completeness scoring, and clause-level negation checking for risky recommendations.
* **`framework_matcher.py` & `rag_framework_matcher.py`** — Parallel content-routing pipelines comparing microsecond static dictionary lookup against dense embedding (`gemini-embedding-001`) and BM25 Reciprocal Rank Fusion retrieval over a shared 146-snippet corpus (`iris_corpus_v3_final.md`).
* **`dry_run_check.py`, `test_negation.py`, `latency_measurement.py`** — Standalone verification, latency benchmarking, and regression scripts used to evaluate the pipeline across synthetic test scenarios (`scenarios.py`).

## Running Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
