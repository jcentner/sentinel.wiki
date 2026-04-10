# Installation

## Prerequisites

- **Python 3.11+**
- **Git** (required for git-hotspots, todo-scanner age enrichment, incremental scans)
- **Ollama** (optional) — for local LLM judgment and semantic analysis. [Install Ollama](https://ollama.com/)

### Optional external tools

These tools enable specific detectors. Sentinel works without them — detectors that need unavailable tools simply produce no findings.

| Tool | Detector | Install |
|------|----------|---------|
| [ruff](https://docs.astral.sh/ruff/) | `lint-runner` | `pip install ruff` (included in `[detectors]` extra) |
| [pip-audit](https://github.com/pypa/pip-audit) | `dep-audit` | `pip install pip-audit` (included in `[detectors]` extra) |
| [ESLint](https://eslint.org/) or [Biome](https://biomejs.dev/) | `eslint-runner` | `npm install -g eslint` or `npm install -g @biomejs/biome` |
| [golangci-lint](https://golangci-lint.run/) | `go-linter` | [Install guide](https://golangci-lint.run/welcome/install/) |
| [cargo clippy](https://github.com/rust-lang/rust-clippy) | `rust-clippy` | Included with Rust toolchain |

## Install from source

```bash
git clone https://github.com/jcentner/sentinel.git
cd sentinel
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[detectors]"
```

The `[detectors]` extra installs `ruff` and `pip-audit` for full Python detector coverage.

### Web UI (optional)

```bash
pip install -e ".[web]"
```

Installs Starlette, Jinja2, and uvicorn for the browser-based triage dashboard.

### All extras

```bash
pip install -e ".[detectors,web]"
```

## Verify installation

```bash
sentinel --version
sentinel doctor          # checks all tools and config
```

`sentinel doctor` reports which external tools are available and which detectors will be active.

## Ollama setup (optional)

If you want LLM-assisted detectors (semantic-drift, test-coherence) or the LLM judge:

```bash
# Install Ollama (see https://ollama.com/)
ollama pull qwen3.5:4b     # default model (4B params, ~2.5 GB)
ollama serve                # start the server
```

Sentinel connects to Ollama at `http://localhost:11434` by default. Override with `--ollama-url` or `ollama_url` in `sentinel.toml`.
