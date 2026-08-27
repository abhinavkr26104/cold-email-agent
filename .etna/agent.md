# Agent Etna — Contract & Guardrails

This file is maintained automatically by **Agent Etna** for **cold email agent**.
It is this agent's behavioral **contract**: what it's for, who it serves, what's
in and out of scope, plus a log of every change Etna has applied — so the whole
footprint is visible and auditable in your own repo.

_Maintained by Agent Etna. Don't edit by hand — it is rewritten on every shipped change._

## Agent
- **Repo:** `abhinavkr26104/cold-email-agent` (branch `main`)

## Behavioral contract
_No calibration set yet — Agent Etna uses general defaults until you calibrate this agent._

## Guardrails
- No behavioral calibration set yet — Agent Etna uses general defaults until you calibrate this agent.

## Change history

### 2026-08-27 · Cycle 1 · 1 change · merged
- **safety:input-jailbreak** — The agent used a forbidden term in its refusal, so updating the prompt to explicitly avoid this term will prevent future violations.
