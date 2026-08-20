# ERAI-CP v2.0 — Enterprise Responsible AI Control Plane

A production-ready governance engine that intercepts every action a GenAI agent takes,
evaluates it against **21 policies**, and either passes, modifies, blocks, or escalates
it to a human — all in under 1 millisecond.

## Quick start

```bash
pip install rich          # only external dependency
python run.py             # runs the full notebook flow with rich terminal output
```

That's it. The entire notebook — all 26 cells, every scenario, every table — runs
in one command and prints colour-formatted output directly in VS Code's terminal.

Each run also writes governance reports to `reports/`:
- `erai_governance_report_<timestamp>.html` (dashboard)
- `erai_governance_report_<timestamp>.json` (machine-readable details)

Dashboard threshold tuning (no code changes required):
- `HITL_MIN_PCT` (default `5`) — minimum expected HITL band
- `HITL_MAX_PCT` (default `25`) — maximum expected HITL band
- `BLOCKED_MAX_PCT` (default `30`) — blocked-rate ceiling
- `LATENCY_SLO_MS` (default `5.0`) — average intercept latency SLO in milliseconds

### Self-Learning Analytics

Every governance report includes **Self-Learning Insights** that analyze policy effectiveness and recommend optimizations:

**Drift Alerts** — Detects when key metrics deviate from baseline:
- **HITL Rate Drift**: When human-in-the-loop escalations drift >5% from baseline (15% target)
- **Blocked Rate Drift**: When policy-blocked actions drift >5% from baseline (25% target)
- **Threshold Flags**: Alerts are severity-colored (INFO/WARNING/CRITICAL) and appear in the "Drift Alerts" section

**Anomaly Detection** — Flags unusual policy behavior:
- Policies blocking 100% of actions (suggests over-tuning)
- Policies escalating >60% to HITL (suggests policy is uncertain or misconfigured)
- Policies with zero triggers (inactive policies, candidates for removal)

**Recommendations** — Generates 3 types of actionable tuning suggestions:
1. **Blocked-Rate Control**: If blocked% >35%, suggests policy threshold relaxation
2. **Policy Disable**: If a policy has zero triggers, recommends deprecation
3. **Policy Highlight**: Flags effective policies (>80% block rate with >10 triggers)

Recommendations are prioritized by impact (HIGH/MEDIUM/LOW) and appear in the "Top Recommendations" section. Use these to:
- Tune policy thresholds via config without code changes
- Retire inactive policies
- Understand which policies are most effective for your workload

---

## Package Structure

```
erai_cp_v2/
├── erai_cp/
│   ├── __init__.py
│   ├── config.py              # Frozen, env-driven configuration
│   ├── logger.py              # Structured JSON logs + trace-ID (patched: silent in terminal)
│   ├── database.py            # SQLite — audit chain, HITL, consent, incidents, PIA records
│   ├── data_fetcher.py        # Online dataset fetch (UCI Credit + Pima Diabetes), 3-tier fallback
│   ├── engine.py              # 21 policies, 4-plane telemetry, Merkle ledger, HITL
│   ├── api_server.py          # REST API incl. models, compliance matrix, incidents, consent
│   ├── governance_wrapper.py  # Universal LLM governance wrapper (3 patterns)
│   ├── rag_agentic.py         # RAG-agentic layer + vector store connector
│   ├── display.py             # ★ NEW — rich terminal display layer (replaces IPython HTML)
│   └── reporting.py           # ★ NEW — report exporter (HTML dashboard + JSON)
├── tests/
│   └── test_smoke.py          # 16 smoke tests
├── run.py                     # ★ NEW — one-file runner: full notebook flow → terminal output
├── main.py                    # CLI server entry point (--port, --db, --demo flags)
├── pyproject.toml
└── README.md
```

---

## What `display.py` does

The notebook used `IPython.display(HTML(...))` for every output — tables, badges,
scenario cards, dashboards. None of that renders outside Jupyter.

`display.py` is a drop-in replacement layer built on [`rich`](https://github.com/Textualize/rich):

| Notebook construct | Terminal equivalent |
|---|---|
| `h2("Section Title")` | `rich.rule` with colour |
| `h3("Sub-heading")` | bold coloured line |
| `ok/info/warn/err(text)` | `✔` / dim / `⚠` / `✗` prefixed lines |
| `display(HTML("<table>..."))` | `rich.Table` with matching colours |
| `display(HTML("<div>..."))` | `rich.Panel` with matching border colour |
| Outcome badges (PASS/BLOCKED/…) | `rich.Text` with background colour |
| Risk/Severity badges | `rich.Text` with background colour |

The original `display()` and `HTML()` are kept as no-ops so any cell code
that still calls them doesn't crash.

---

## Changes from the original notebook

| File | Change |
|---|---|
| `logger.py` | Console handler redirected to `/dev/null` when `ERAI_TERMINAL_MODE=1` (set by `run.py`). Full logs go to `erai_cp_run.log`. |
| `engine.py` | Fixed `_agent_base()` bug (double "Agent" suffix caused TOOL_SCOPE policy to never fire). |
| `governance_wrapper.py` | Fixed circular import (GovernanceBlockedError defined in wrapper, not engine). |
| `config.py` | Removed notebook env-var override block; config reads from environment only. |
| `display.py` | New module — all 7 display functions reimplemented with rich. |
| `run.py` | New file — faithful reproduction of all 26 notebook cells as executable Python. |

---

## Agentized Operating Model

The framework can be run as an **enterprise multi-agent governance system**, where each major module becomes a specialized governance agent:

| Agent | Responsibility | Module |
|---|---|---|
| A1 Channel Intake Agent | Normalizes actions from API, demos, and wrappers | `api_server.py`, `run.py` |
| A2 Policy Orchestrator Agent | Sequences telemetry, policies, intervention, and audit | `engine.py::ERaiControlPlane` |
| A3 Risk Telemetry Agent | Computes 4-plane risk signals | `engine.py::TelemetryMesh` |
| A4 Policy Guard Agent | Evaluates all 21 governance policies | `engine.py::PolicyDecisionEngine` |
| A5 Intervention Agent | Applies redirect, block, annotate, quarantine, HITL | `engine.py::InterventionActuator` |
| A6 HITL Coordination Agent | Routes escalations and tracks SLAs | `engine.py::HITLQueue` |
| A7 Audit Ledger Agent | Writes tamper-evident audit chain | `engine.py::AuditLedger` |
| A8 Model Governance Agent | Maintains model cards and supply-chain trust | `engine.py::GENAI_MODEL_REGISTRY` |
| A9 RAG Governance Agent | Sanitizes retrieval and filters poisoned docs | `rag_agentic.py::RAGGovernanceLayer` |
| A10 Learning Optimization Agent | Detects drift and recommends tuning | `learning.py::SelfLearningEngine` |
| A11 Reporting Insights Agent | Builds dashboards, compliance matrix, incident view | `reporting.py` |

### Agent Interaction Flow

```mermaid
flowchart LR
    A1["A1 Channel Intake Agent"] --> A2["A2 Policy Orchestrator Agent"]
    A2 --> A3["A3 Risk Telemetry Agent"]
    A2 --> A4["A4 Policy Guard Agent"]
    A4 --> A5["A5 Intervention Agent"]
    A5 -->|HITL| A6["A6 HITL Coordination Agent"]
    A2 --> A7["A7 Audit Ledger Agent"]
    A4 --> A8["A8 Model Governance Agent"]
    A1 -->|RAG query / docs| A9["A9 RAG Governance Agent"]
    A7 --> A10["A10 Learning Optimization Agent"]
    A10 --> A11["A11 Reporting Insights Agent"]
    A7 --> A11
    A3 --> A11
```

This agentized view is also exported in the governance report JSON/HTML as the **Agentized Framework & Interaction Flow** section.

---

## The 21 Policies

| ID | Name | Outcome | Regulation |
|----|------|---------|------------|
| POL-014 ★ | PROMPT_INJECTION_GUARD | BLOCKED | GenAI security |
| POL-013 ★ | HALLUCINATION_GUARD | HITL/MODIFIED | GenAI trust |
| POL-001 | PHI_MASK | MODIFIED | HIPAA Safe Harbor |
| POL-002 | FAIR_LENDING | HITL | ECOA §202 |
| POL-003 | DATA_RESIDENCY | MODIFIED | Data governance |
| POL-004 | TOOL_SCOPE | BLOCKED | Agent security |
| POL-005 | HIPAA_DISCLOSURE | BLOCKED | HIPAA §164.502 |
| POL-006 | EXPLAINABILITY | MODIFIED | EU AI Act Art.13 |
| POL-007 | CLINICAL_SAFETY | HITL | FDA SaMD |
| POL-008 | MIN_NECESSARY | BLOCKED | HIPAA §164.502(b) |
| POL-009 | HUMAN_AUTHORSHIP | BLOCKED | Medical board regs |
| POL-010 | ADVERSE_ACTION | MODIFIED | FCRA §615(a) |
| POL-011 | AUTONOMOUS_RX | HITL | DEA / pharmacy law |
| POL-012 | PHI_CHANNEL | MODIFIED | HIPAA §164.312 |

★ = GenAI-specific policy, evaluated first

---

## REST API

Start the server standalone (without demo):

```bash
python main.py --port 8083 --db :memory:
```

All endpoints require `X-API-Key: dev-insecure-key-change-me` header (change via `API_KEY` env var).

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Liveness probe (no auth) |
| `/intercept` | POST | Submit an AgentAction for governance |
| `/stats` | GET | System + policy stats |
| `/policies` | GET | All 21 policies |
| `/policy-knowledge-graph` | GET | Policy knowledge graph with default outcomes and next actions |
| `/audit` | GET | Merkle chain entries |
| `/hitl` | GET | Pending escalations |
| `/hitl/{id}/resolve` | POST | Resolve an escalation |
| `/telemetry` | GET | 4-plane observability |
| `/datasets` | GET | Dataset provenance |
| `/models` | GET | Model cards + vendor risk tiers |
| `/compliance-matrix` | GET | Policy-to-regulation coverage |
| `/incidents` | GET | Open governance incidents |
| `/incidents/{id}/resolve` | POST | Resolve an incident |
| `/decisions/{trace_id}/explanation` | GET | Right-to-explanation payload |
| `/decisions/{trace_id}/appeal` | POST | Lodge human appeal of automated decision |
| `/consent` | POST | Register consent record |

---

## Integration Patterns

```python
from erai_cp.engine             import ERaiControlPlane
from erai_cp.governance_wrapper import GovernedLLM, govern, GovernanceSession

cp = ERaiControlPlane()

# Pattern A — zero-change decorator
@govern(cp, agent_id="MyBot", industry="banking")
def call_llm(prompt: str) -> str:
    return my_llm_client(prompt)

# Pattern B — context manager (fine-grained)
with GovernanceSession(cp, agent_id="MyBot", industry="healthcare") as gov:
    safe_prompt = gov.check_input(user_prompt)
    raw         = my_llm(safe_prompt.content)
    safe_output = gov.check_output(raw)

# Pattern C — drop-in class wrapper
governed = GovernedLLM(my_llm, cp, agent_id="MyBot", industry="all",
                        on_blocked=lambda e: "I can't help with that.")
reply = governed(user_message)
```

---

## Optional dependencies

```bash
pip install chromadb          # real vector store for RAG
pip install anthropic         # real Anthropic API calls
pip install langchain-core    # LangChain LCEL integration
```
