# Deep Research Agent

**Week 2 project** from the [ed-donner/agents](https://github.com/ed-donner/agents) course.

A multi-agent deep research pipeline built with OpenAI Agents SDK. Given a query, it plans web searches, runs them in parallel, writes a detailed report, and emails it.

## Architecture

```
Query
  |
  v
Planner Agent  -->  WebSearchPlan (structured output)
  |
  v
Search Agent x5  (asyncio.gather - parallel)
  |
  v
Writer Agent  -->  ReportData (structured output)
  |
  v
Email Agent  -->  sends HTML email
```

## What this project covers

- OpenAI Agents SDK: Agent, Runner, trace
- `@function_tool` decorator (no manual JSON schema)
- `asyncio.gather` for parallel agent execution
- Pydantic BaseModel for structured outputs at every step
- `as_tool()` and handoffs for agent delegation
- Output guardrails
- SMTP email integration
- Orchestration by code (deterministic Python flow)

## Key files

| File | Purpose |
|------|---------|
| `1_lab1.ipynb` | SDK basics: Agent, Runner, trace, streaming, @function_tool, SQLiteSession |
| `2_lab2.ipynb` | Orchestration: parallel agents, as_tool(), handoffs, email |
| `3_lab3.ipynb` | Structured outputs, guardrails, multi-provider models |
| `4_lab4.ipynb` | Deep research agent: WebSearchTool + 4-agent pipeline |
| `deep_research/` | Standalone deep research implementation |
| `messenger.py` | Email + Pushover helpers |

## Setup

```bash
cp .env.example .env    # OPENAI_API_KEY + EMAIL_* or PUSHOVER_*
uv sync
uv run jupyter notebook
```

---

My notes on every concept in this project: `private-rima/openai-sdk.html` (open locally in browser).
