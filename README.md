# LLM Prompt Evaluation Pipeline

Evaluates LLM-generated workout plans using [DeepEval](https://github.com/confident-ai/deepeval) as an LLM-as-a-Judge framework. Single entry point: `llm-prompt-evaluation.ipynb`.

## Setup

```bash
pip install -U deepeval openai pandas python-dotenv
```

**API keys** — set them directly in the notebook's config cell, or via `.env` (cell values take priority):

```
OPENAI_API_KEY=...           # DeepEval evaluation model
OPENROUTER_API_KEY_MODEL=... # generation model via OpenRouter
```

`.env` is created automatically on first run if it doesn't exist.

## Running

**Option 1 — Google Colab (no local setup required)**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://githubtocolab.com/kristian-dobes/llm-prompt-evaluation/blob/main/llm-prompt-evaluation.ipynb)

Place your `.env` file at `/content/.env` before running, or set the API keys directly in the config cell.

**Option 2 — Local**

Open `llm-prompt-evaluation.ipynb` and run all cells top to bottom.

**Prompts** — place `.txt` or `.md` files in `prompts/`, or add strings to `MANUAL_PROMPTS` in the notebook. Both sources are always combined.

**Models** — edit `MODEL_NAME` (any model available on OpenRouter) and `EVALUATION_MODEL_NAME` (DeepEval evaluation model, defaults to `gpt-4.1`) in the config cell.

**Outputs:**
- `responses/` — saved generated LLM response JSON + Markdown
- `evaluation_results_deepeval.csv` — full scored results table
- `evaluation_results/` — per-response Markdown reports
- `deepeval_results/` — raw DeepEval run artifacts
