# Logitaka — Repository Root

> **For AI agents — read this before touching anything.**
> This file is the navigation map. Load only the section relevant to your task.

---

## Repository map

```
logitaka.com/
├── frontend/          ← Astro landing site (source + build)
├── docs/              ← Product docs, fact sheets, copy, landing handoffs
│   └── landing-handoff/   ← Multi-agent orchestration for landing updates
└── testing/
    └── personas/      ← UX test personas (NOT landing code — separate context)
```

---

## Boundary rules for agents

### 🖥️ Task: landing / frontend code
- Work inside **`frontend/`** and **`docs/`** only.
- Entry point for orchestrated updates: [`docs/landing-handoff/00_COORDINATION.md`](docs/landing-handoff/00_COORDINATION.md)
- Ground truth for all facts and features: [`docs/landing-handoff/00_FACT_SHEET.md`](docs/landing-handoff/00_FACT_SHEET.md)
- **Do NOT load `testing/`** — it is irrelevant to landing work and will pollute your context.

### 🧪 Task: UX persona testing
- Work inside **`testing/personas/`** only.
- Entry point: [`testing/personas/README.md`](testing/personas/README.md)
- Each persona lives in its own subdirectory with `PERSONA.md`, `STATE.md`, `SESSION_LOG.md`, `FINDINGS.md`.
- **Do NOT load `frontend/` or `docs/`** — you don't need the codebase to run a test session.

---

## Deploy

Only `frontend/dist/` is deployed via FTP to production.  
Source files, docs, and the `testing/` folder never ship.  
Active branch: `main`.
