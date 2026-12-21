# Developer Platform Support Agent

Phase 3 capstone project for **Domain #6 — Developer Platform Support Bot**.

## Assignment scope (high level)

This project builds a support-ticket agent workflow with LangGraph. The required capabilities include ticket classification and routing, tool-calling specialists under a supervisor, ingress and egress guardrails, SQLite checkpoint persistence, severity-gated write actions behind human approval, state forensics with checkpoint correction and time travel, and a FastAPI service with a minimal UI.

## Provider and model

- Provider: Google Gemini
- Preferred model (default): `gemini-3.8-flash`
- Secondary candidate (documented only; no automatic fallback): `gemini-3.5-flash-lite`
- API key variable: `GEMINI_API_KEY` (see `.env.example`)

## Implementation stages

| Stage | Description | Status |
|---|---|---|
| M0 | Repository foundation | In progress |
| M1 | Core domain and workflow foundation | Not started |
| M2 | Tool binding and bounded ReAct execution | Not started |
| M3 | Ingress/egress guardrails | Not started |
| M4 | Persistence and context management | Not started |
| M5 | Specialist agents and supervisor | Not started |
| M6 | Severity-gated write preparation and human approval | Not started |
| M7 | Forensics, checkpoint correction, and time travel | Not started |
| M8 | FastAPI, streaming, and minimal UI integration | Not started |
| M9 | End-to-end verification and demonstration | Not started |

## Development status

M0 (repository foundation) is in progress. No application code is implemented yet. Features are listed as planned until their stage is complete.
