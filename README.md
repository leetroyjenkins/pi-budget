# pi-budget

A zero-based budgeting app designed to run on a Raspberry Pi on your local network.

> **Status: In Development** — Planning and architecture are complete. Implementation is in progress.

## Overview

A planning and forecasting tool for household budgeting. This is **not** a transaction tracker — it's a forward-looking budgeting app built around zero-based budgeting principles.

### Planned Features

- Virtual funds management (allocate every dollar)
- Multi-person household support
- Income allocation across pay periods
- Monthly expense planning by category
- Savings goal tracking
- Flask + PostgreSQL, deployed via Docker on a Raspberry Pi

## Planning Docs

See the [`docs/`](docs/) folder for:

- [`FUNCTIONAL_REQUIREMENTS.md`](docs/FUNCTIONAL_REQUIREMENTS.md) — full feature spec
- [`DATABASE_SCHEMA.md`](docs/DATABASE_SCHEMA.md) — schema design
- [`PROJECT_PLAN_DOCKER.md`](docs/PROJECT_PLAN_DOCKER.md) — Docker deployment plan

## Related

- [pi-house](https://github.com/leetroyjenkins/pi-house) — A companion Raspberry Pi app for house expense tracking and to-do lists. The infrastructure setup in that repo (Docker, GitHub Actions CI/CD, Raspberry Pi deployment) is the same pattern this app will use.
