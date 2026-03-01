# Session 5 — Reliability

This is the Session 5 code from the AI Engineering course. We take the intermediate puzzle agent from Session 2 and harden it for real-world use.

## What changed from Session 2

The Session 2 agent worked fine in demos but had a few obvious problems that would bite you in production:

- A bare `while True` loop with no exit condition other than the LLM stopping
- No retry logic — any transient API error would crash the whole thing
- No timeout — a slow response would hang forever
- No input validation — anything goes in
- No visibility into how many tokens/calls were used

This session fixes all of that.

## What's in the code

**`reliable_intermediate_agent.py`**

Same puzzle agent behavior as Session 2 — the LLM checks available puzzles, validates quality, retrieves one, and presents it. The agent logic hasn't changed. What's different is everything around it:

- `call_llm_with_retry` — retries on transient errors with exponential backoff (1s, 2s, 4s). Skips retrying on auth errors or bad requests since those won't fix themselves.
- Max iterations cap — the `while True` loop is now bounded at 10 iterations. If it hits that, the agent stops and returns an error instead of looping forever.
- Wall-clock timeout — independent of iteration count. If the whole run exceeds 5 seconds, it stops. Useful when a single LLM call hangs.
- Input validation — rejects inputs over 100 characters before the agent even starts.
- Cost tracking — prints token counts and estimated cost at the end of each run.

## Setup

You need a puzzle file at `C:\puzzle\puzzle.txt`. The format is just numbered puzzles in sequence — `Puzzle 1`, `Puzzle 2`, etc.

Create a `.env` file with your OpenAI key:

```
OPENAI_API_KEY=your-key-here
```

Install dependencies:

```bash
pip install litellm python-dotenv
```

Run it:

```bash
python reliable_intermediate_agent.py
```

## Course context

Part of a hands-on AI engineering course for software engineers. Each session builds on the last — Session 2 covered the basic agent loop, Session 4 (this one in the original numbering) is about making that loop production-worthy.

The focus is on patterns engineers already understand — retry logic, timeouts, input validation — applied to LLM-based systems.
