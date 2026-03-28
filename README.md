# Session 5: Reliability

Session 5 code from the AI Engineering Course. We take the intermediate puzzle 
agent from Session 4 and harden it for real-world use.

## What Changed from Session 4

The Session 4 agent worked fine in demos but had some obvious problems that would 
bite you in production:

- A bare `while True` loop with no exit condition other than the LLM stopping
- No retry logic - any transient API error would crash the whole thing
- No timeout - a slow response would hang forever
- No input validation - anything goes in
- No visibility into how many tokens or calls were used

This session fixes all of that.

## What's in the Code

**`reliable_intermediate_agent.py`**

Same puzzle agent behaviour as Session 4 - the LLM checks available puzzles, 
retrieves one, and presents it. The agent logic hasn't changed. What's different 
is everything around it:

- `call_llm_with_retry` - retries on transient errors with exponential backoff 
  (1s, 2s, 4s). Auth errors and bad requests are not retried since those won't 
  fix themselves.
- Max iterations cap - the agent loop is now bounded at 10 iterations. If it hits 
  that limit, it stops and returns an error instead of running forever.
- Wall-clock timeout - independent of iteration count. If the whole run exceeds 
  5 seconds, it stops. Catches cases where a single LLM call just hangs.
- Input validation - rejects inputs over 100 characters before the agent starts.
- Cost tracking - prints token counts and estimated cost at the end of each run.

## Setup

You need a puzzle file at `C:\puzzle\puzzle.txt`. The format is numbered puzzles 
in sequence - `Puzzle 1`, `Puzzle 2`, and so on.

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

## Course Context

Part of a hands-on AI engineering course for software engineers. Each session 
builds on the last - Session 4 covered the agent loop and state tracking, 
Session 5 is about making that loop production-worthy.

The focus is on patterns engineers already know - retry logic, timeouts, input 
validation - applied to LLM-based systems.
