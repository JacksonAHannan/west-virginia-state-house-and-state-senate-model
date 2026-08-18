# West Virginia legislative models

This repository is the West Virginia implementation of a common research system
for state House and Senate elections, candidate margin overperformance (CMO),
legislator ideology, and district-level forecasting across the U.S. South.

The repository is scaffolded for reproducible research. State-specific data
ingestion is not considered implemented until its source contracts, tests, and
validation gates are present.

## Repository map

- `config/state.yaml` — state identity and adapter configuration
- `scripts/` — ingestion, normalization, modeling, validation, and site builds
- `scripts/tests/` — automated contract and regression tests
- `data/raw/` — immutable source artifacts (normally local and untracked)
- `data/processed/` — reproducible normalized tables and model outputs
- `research/` — analyst-authored research products when introduced
- `dashboard/` — source assets for public-facing pages
- `docs/` — deployable GitHub Pages output only
- `project_docs/` — architecture, contracts, methods, audits, and plans
- `artifacts/site/` — local standalone builds

Start with [the architecture guide](project_docs/ARCHITECTURE.md), then read
[the state adapter guide](project_docs/STATE_ADAPTER_GUIDE.md) before adding a
source. Automation and coding agents must follow [AGENTS.md](AGENTS.md).

## Project status

Initial architecture scaffold. No forecast or research result should be
published until the validation gates in `project_docs/ARCHITECTURE.md` pass.

