# LLM Prompt Evaluation Pipeline

Evaluates LLM-generated workout plans using [DeepEval](https://github.com/confident-ai/deepeval) as an LLM-as-a-Judge framework. Single entry point: `llm_experiment_deepeval_notebook.ipynb`.

## Setup

```bash
pip install -U deepeval openai pandas python-dotenv
```

**API keys** — set them directly in the notebook's config cell, or via `.env` (cell values take priority):

```
OPENAI_API_KEY=...           # DeepEval evaluation model
OPENROUTER_API_KEY_MODEL=... # generation model via OpenRouter
```

`.env` is created automatically on first run if it doesn't exist. On Google Colab, place it at `/content/.env`.

## Running

Open `llm_experiment_deepeval_notebook.ipynb` and run all cells top to bottom.

**Prompts** — place `.txt` or `.md` files in `prompts/`, or add strings to `MANUAL_PROMPTS` in the notebook. Both sources are always combined.

**Models** — edit `MODEL_NAME` (any model available on OpenRouter) and `EVALUATION_MODEL_NAME` (DeepEval evaluation model, defaults to `gpt-4.1`) in the config cell.

**Outputs:**
- `responses/` — saved generated LLM response JSON + Markdown
- `evaluation_results_deepeval.csv` — full scored results table
- `evaluation_results/` — per-response Markdown reports
- `deepeval_results/` — raw DeepEval run artifacts
