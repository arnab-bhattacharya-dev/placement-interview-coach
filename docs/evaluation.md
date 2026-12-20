# Evaluation method

`evaluate_system.py` calls `/api/evaluate` through Flask's test client (no browser needed).

**Data:** 3 questions (Software Developer: process vs thread; Cloud / DevOps Engineer: IaaS vs PaaS vs SaaS; HR: a team challenge),
each with 3 author-written answers labelled good, average and poor.

**Runs:** each answer is sent `REPEATS` times (default 3, first command-line argument) with `EVAL_PAUSE` seconds between calls (default 5). Default total: 27 calls.

**A reply is valid when:** HTTP 200, score is a number from 0 to 10, strengths and improvements are lists, and a model answer is present.

**Metrics printed:**
- valid structured replies (count and %)
- mean response time (s)
- mean score for good, average and poor answers
- mean score spread (population SD across repeats of the same answer)
- questions with correct ordering (good > average > poor), out of 3
- model used

Per-call results are saved to `evaluation_results.csv` (ignored by git).

## Results (20 December 2026, 3 repeats, 27 calls)
Full output: [evaluation_run_2026-12-20.txt](evaluation_run_2026-12-20.txt). Per-call results: [evaluation_results_2026-12-20.csv](evaluation_results_2026-12-20.csv).

| Metric | Value |
|---|---|
| Valid replies | 27 / 27 (100.0 %) |
| Mean score good / average / poor | 9.33 / 5.33 / 1.56 |
| Per question (good / average / poor) | Software Developer 10 / 6 / 1; Cloud / DevOps 10 / 7 / 2; HR 8 / 3 / 1.67 |
| Mean score SD on repeats | 0.05 |
| Correct ordering | 3 / 3 |
| Mean response time (s) | 1.4 |
| Models | gemini-flash-lite-latest (calls 1-14), gemini-3.5-flash-lite (15-26), gemini-3.1-flash-lite-preview (27) |

Three HTTP 503 (busy) replies during the run were handled by the fallback logic; no call failed.
