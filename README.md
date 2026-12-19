# agent-runtime-core

A minimal, bounded tool-calling agent runtime in Python built on an OpenAI-compatible transport layer (configured by default for the Gemini API).

The runtime separates **control flow and reasoning** (handled by the LLM) from **deterministic execution** (handled by local Python functions). It exposes JSON schemas to the model, dispatches requested calls safely, isolates execution faults as structured tool messages, and enforces a strict step ceiling.

## Architecture

- **Schema Adapter (`tool`)**: Converts Python functions, docstrings, and typed parameter specs into OpenAI-compatible JSON function declarations.
- **Registry & Dispatch (`TOOLS` / `FUNCTIONS`)**: Decouples what the model is allowed to *request* (schema menu) from what the host runtime is allowed to *execute* (local callables).
- **Bounded Loop (`run_agent`)**:
  - Maintains stateful conversation memory in `messages` (`system`, `user`, `assistant`, `tool`).
  - Appends assistant `msg` objects verbatim so provider metadata (e.g., Gemini `thought_signature`) is preserved across turns.
  - Wraps argument parsing and invocation in `try/except`, returning errors back to the model as `tool` messages instead of crashing the runtime.
  - Enforces `max_steps` to prevent runaway loops.

## Built-in Example Tools

- `price_with_gst(price, gst_percent)` — Computes post-GST price rounded to two decimals.
- `months_to_save(target, saving_per_month)` — Calculates whole months required to reach a target using ceiling division.
- `emi(principal, annual_rate_percent, months)` — Computes equated monthly instalments (EMI) using the standard compounding formula.

## Setup & Usage

### Google Colab (Default)
1. Store your API key in **Colab Secrets** under `GEMINI_API_KEY` (with Notebook access enabled).
2. Open and run `agent_workshop_2.py` in Colab (note: Cell 1 uses Colab's `!pip install -q openai gradio` magic command).

### Configuration
Environment variables override the defaults without changing runtime code:
- `GEMINI_API_KEY` — API key for the target endpoint.
- `AGENT_BASE_URL` — Defaults to `https://generativelanguage.googleapis.com/v1beta/openai/`.
- `AGENT_MODEL` — Defaults to `gemini-3.8-flash`.

### Example Run
```python
SYSTEM = "You are a careful assistant. Use the tools for every calculation."
question = (
    "A laptop costs Rs 52,000 before 18% GST. I save Rs 4,500 a month. "
    "After how many months can I buy it?"
)
answer = run_agent(question, TOOLS, FUNCTIONS, SYSTEM)
print(answer)
