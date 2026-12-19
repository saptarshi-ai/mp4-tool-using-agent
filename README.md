# MP4 · Tool-Using Agent — a task assistant that acts

Week 18 graded mini project (MP4) for the IITM Pravartak Agentic AI & RAG Engineering programme. Saptarshi Sengupta.

A small agent that answers multi-step questions by reasoning, calling tools, reading what comes back and deciding the next step from it, until it can answer. It prints a Thought → Action → Observation trace for every step and keeps going when a tool fails.

It runs fully offline. The course's mock LLM makes the decisions step by step from the observations so far; my part is the tools, the ReAct loop, the error handling and the metrics.

## Results

From `logs/run_all_output.txt` (Restart & Run All):

| Run | Tasks completed | Tasks actually answered | Tool calls | Failed (caught) | Tool success rate |
|---|---|---|---|---|---|
| 5 provided tasks | 5/5 | 4/5 | 9 | 1 | 8/9 = 88.9% |
| My 3 tasks | 3/3 | 2/3 | 7 | 1 | 6/7 = 85.7% |

- "What is 10 divided by 0?": `calculate` raises `ZeroDivisionError`, the loop turns it into an `ERROR:` observation, and the agent answers safely instead of crashing.
- "What is the finance headcount?" (my task): `lookup` raises `KeyError` for a fact that doesn't exist; handled the same way.
- 47 assert checks pass: tool sequences per task, answers, both failures, an unknown tool, bad arguments, a malformed step and the `max_iter` guard.

"Completed" counts a safe refusal as finished, so I also report tasks actually answered. The reflection explains why.

## What I built

| Section | What |
|---|---|
| §1 Tools | `calculate` (safe arithmetic via the syntax tree, no `eval`), `search_docs`, `lookup` (raises on a missing key), `convert_days_to_weeks` |
| §3 Loop | `run_agent`: ask the model → run the tool in `try/except` → feed the observation back → stop on a final answer; `max_iter` guard; the decision function is a parameter |
| §5 Metrics | Task completion rate, tool calls, failures, tool success rate (successful ÷ total calls), tasks answered |
| §6 Own task | New tool `check_threshold`; expense questions use `search_docs` → `check_threshold` → `calculate`. The \$50 limit is read from the policy text, and the answer flips with the observation (\$85 vs \$30) |
| §7 Checks | 47 plain `assert` checks with scripted fake models |
| §8 Reflection | Short reflection, evidence, limitations, next steps (also in `mp4_reflection.md`) |

The provided data, the mock LLM and the task list are unchanged from the course starter.

## Run it

```bash
pip install jupyter
jupyter notebook AI-RAG_MP4_Notebook_Sengupta.ipynb   # then Kernel → Restart & Run All
```

No API key and no other packages needed. `AI-RAG_MP4_Notebook_Sengupta.html` is the same executed notebook for reading in a browser.

## Files

| File | What it is |
|---|---|
| `AI-RAG_MP4_Notebook_Sengupta.ipynb` | Completed starter notebook, executed top to bottom |
| `AI-RAG_MP4_Notebook_Sengupta.html` | HTML copy of the executed notebook |
| `mp4_reflection.md` | Reflection and analysis |
| `logs/run_all_output.txt` | Plain-text output of every cell |
| `requirements.txt` | Only `jupyter` to open the notebook |
