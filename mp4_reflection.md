# MP4 · Tool-Using Agent — Reflection

Saptarshi Sengupta · Week 18 Graded Mini Project

**Reflection (the 2–3 sentences the brief asks for).** On every step the loop asks the model what to do next, runs the tool it picks inside a `try/except`, and appends the result to the message history, so the next decision is made from what was actually observed; it stops on a final answer or after six iterations. One way it fails is a tool raising: `calculate("10 / 0")` and `lookup("finance_headcount")` both throw. Without handling, the exception would end the run. With it, the error becomes an `ERROR:` observation the model can read, so it gives a safe answer instead of crashing or making a number up.

### Evidence from the run above

| Run | Tasks completed | Tasks actually answered | Tool calls | Failed (caught) | Tool success rate |
|---|---|---|---|---|---|
| Provided tasks (§4–5) | 5/5 | 4/5 | 9 | 1 | 8/9 = 88.9% |
| My tasks (§6) | 3/3 | 2/3 | 7 | 1 | 6/7 = 85.7% |

All 47 robustness checks in §7 pass, including an unknown tool, wrong arguments, a malformed step and a runaway loop stopped by `max_iter`.

### What worked

- **The sequences came out of the loop, not a script.** For the headcount question the second `lookup` only happened after the agent had seen `12`, and `calculate("12 + 8")` only after it had seen `8`. Each step depended on the observation before it.
- **Observations changed the answer.** My expense task runs the same three tools for \$85 and \$30, but the `check_threshold` result ("over" vs "within") flips the answer from "keep the receipt" to "no receipt needed". The \$50 limit itself is read from the `search_docs` result, so if the policy changed, the answer would follow.
- **Both planted failures were contained.** Divide-by-zero and the missing fact each produced one `ERROR:` observation, the model saw it on the next step and stopped. Nothing crashed.

### Limitations

1. **"Completed" flatters the result.** All 5 provided tasks reached a final answer, but only 4 answered the question; the divide-by-zero task ends in a polite refusal. That's the right behaviour here, but on a bigger task set a completion metric that counts refusals as successes would hide real problems, so I report both numbers.
2. **The mock reads observations by substring.** It checks for `"5.4"`, `"12"` and `"8"` in the joined observations. If the HR headcount were 18, the `"8"` check would already pass and it would skip the IT lookup and add the wrong numbers. A real model fails in different ways, but the lesson carries over: deciding from observations is only as good as how they're read.
3. **Every error is treated as final.** That's correct for `10 / 0` (a permanent error; retrying won't help) but wrong for a timeout or a rate limit, which should be retried with backoff.
4. **The Thought lines are reconstructed.** The mock returns only the action, so my loop writes the Thought from what has been observed so far. With a real model it would come from the model's own reasoning.
5. **No per-call timeout.** Every tool here is local and instant; a tool that calls a network service could hang the loop.

### What I'd improve next

- Classify errors as transient or permanent: retry transient ones with exponential backoff, fail fast on permanent ones, and add a circuit breaker around external tools.
- Put a timeout on every tool call.
- Validate tool arguments against a schema (e.g. Pydantic) before calling, so bad arguments are rejected with a clear message instead of a `TypeError`.
- Swap the mock for a real model with function calling (the optional stretch). `run_agent` already takes the decision function as a parameter, so the loop, tools, error handling and metrics stay as they are.
