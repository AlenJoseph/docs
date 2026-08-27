# ITZA POC — Mintlify docs

Documentation site for the ITZA interview POC: learner events → Kafka → Flink → PostgreSQL → Neo4j → AI copilot.

## Local preview

```bash
npm i -g mint
mint dev
```

Open [http://localhost:3000](http://localhost:3000).

## Content

| Path | Purpose |
|------|---------|
| `index.mdx` | System map and reading order |
| `docs/*.mdx` | End-to-end walkthrough through ADRs |
| `mocks/*.mdx` | Design mocks and senior debug incidents |
| `events/schemas/` | JSON Schema contracts for `learning.events` |
| `docs.json` | Mintlify navigation and theme |

Pushing to `main` deploys on Mintlify when this repo is connected to a Mintlify project.
