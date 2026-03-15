# Installation Guide

## Prerequisites

- Python 3.10 or higher
- pip package manager

## Install Dependencies

```bash
cd agent-observability
pip install -r requirements.txt
```

## Verify Installation

```python
from agent_observability import AgentTracer, AgentLogger, MetricsCollector

tracer = AgentTracer()
print("Installation successful!")
```

## Usage

### As a local package

```bash
pip install -e .
```

### Run the examples

```bash
python examples/traced_agent.py
python examples/view_dashboard.py
```

## Storage

By default, `ObservabilityStore` creates a local SQLite database file. No external database setup is required. Pass a custom path to control where data is stored:

```python
from agent_observability import ObservabilityStore

store = ObservabilityStore("path/to/my_data.db")
```

## Troubleshooting

- **ImportError**: Make sure you are running Python 3.10+ and have installed `pydantic>=2.0`.
- **Database errors**: Ensure the directory for your SQLite database file is writable.
- **Dashboard not rendering**: The generated HTML file uses Chart.js via CDN. An internet connection is required to view charts.
