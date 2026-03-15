# Agent Observability

## 💖 Support This Project — Donations Keep It Free!

If this project saves you time or helps you build better AI agents, please consider supporting its continued development.

**Bitcoin (BTC):**
`bc1pzwa89e05x3ym25729tdduc0t77ktpe2xf24mwlw6ryamx3dz6v9q478eul`

**Solana (SOL):**
`DScse4Skd1JpW3sc7RrdMeJdZVkUpXw6X98B28Uv9Gmp`

---

## Overview

A production-quality, full observability stack for AI agents. Capture traces, logs, metrics, and session replays to understand exactly what your agents are doing and why.

### Features

- **Tracing** — Structured traces with spans for every agent action, tool call, and LLM request
- **Logging** — Leveled, filterable, exportable logs tied to trace context
- **Metrics** — Token usage, latency, cost, and error rate collection with summaries
- **Dashboard** — Auto-generated HTML dashboard with Chart.js visualizations
- **Replay** — Step-by-step trace replay for debugging and auditing
- **Alerts** — Rule-based alerting on any metric threshold
- **Persistence** — SQLite-backed storage for all observability data

## Quick Start

```python
from agent_observability import AgentTracer, AgentLogger, MetricsCollector

# Initialize
tracer = AgentTracer()
logger = AgentLogger()
metrics = MetricsCollector()

# Start a trace
trace_id = tracer.start_trace(name="research-task")

# Add spans for each step
span_id = tracer.add_span(trace_id, name="llm-call", attributes={"model": "gpt-4", "prompt_tokens": 150})

# Log events
logger.log("info", "Agent started research task", trace_id=trace_id)

# Record metrics
metrics.record_tokens(trace_id, prompt_tokens=150, completion_tokens=80)
metrics.record_latency(trace_id, span_id, duration_ms=320.5)
metrics.record_cost(trace_id, cost_usd=0.0045)

# End trace
tracer.end_trace(trace_id)

# Get a summary
print(metrics.get_summary())
```

## Dashboard

Generate a visual HTML dashboard with token usage, cost, latency, and error rate charts:

```python
from agent_observability import Dashboard, ObservabilityStore

store = ObservabilityStore("my_agent.db")
dashboard = Dashboard(store)
dashboard.generate_html("dashboard.html")
```

## Alerting

Set up rules to catch anomalies:

```python
from agent_observability import AlertManager

alerts = AlertManager()
alerts.add_rule("high_latency", metric="latency_ms", threshold=5000, operator="gt")
alerts.add_rule("cost_spike", metric="cost_usd", threshold=1.0, operator="gt")

# Check against current metrics
triggered = alerts.check_rules(metrics.get_summary())
```

## Replay

Replay agent traces step-by-step for debugging:

```python
from agent_observability import TraceReplayer

replayer = TraceReplayer()
replayer.load_trace(trace_id, store)
replayer.replay_step_by_step()
replayer.export_report("trace_report.json")
```

## Architecture

```
agent_observability/
├── __init__.py          # Public API exports
├── tracer.py            # Distributed tracing with spans
├── logger.py            # Structured, leveled logging
├── metrics.py           # Token, latency, cost, error metrics
├── dashboard.py         # HTML + Chart.js dashboard generation
├── replay.py            # Trace replay and report export
├── alert.py             # Rule-based alerting engine
└── store.py             # SQLite persistence layer
```

## Installation

```bash
pip install -r requirements.txt
```

See [INSTALL.md](INSTALL.md) for detailed instructions.

## License

MIT License — see [LICENSE](LICENSE) for details.
