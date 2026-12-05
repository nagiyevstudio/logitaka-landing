# UX Persona Testing — Entry Point

> **For AI agents running a test session:**
> Read this file first. Then load only the persona folder you are working with.
> Do NOT load `frontend/` or `docs/` — you don't need the landing codebase here.

---

## What this is

Live UX testing of the Logitaka app (not the landing site).  
An AI agent plays a persona; a human operator mirrors actions on the real site and
reports back via screenshots or text. Bugs and friction points are logged and
later handed off to the codebase.

## Session protocol

```
1. Read  → persona/STATE.md        (where we are right now)
2. Read  → persona/SESSION_LOG.md  (what happened in previous sessions)
3. Act   → play the persona, one action at a time
4. After each operator response → update STATE.md if account state changed
5. Log findings inline → persona/FINDINGS.md  (tag: [BUG] [UX] [Q])
6. End of session → append a summary block to SESSION_LOG.md
```

## Personas

| Folder | Name | Archetype | Status |
|--------|------|-----------|--------|
| [`marcus-webb/`](marcus-webb/) | Marcus Webb, 34, Austin TX | Solo Founder / Fractional PM | 🟡 Ready — not started |

*Add a row here each time a new persona is created.*

---

## File roles (per persona)

| File | Purpose | Changes |
|------|---------|---------|
| `PERSONA.md` | Who they are — fixed profile, psychology, goals, pains | Once, at creation |
| `STATE.md` | Current account state — plan, projects created, last action | After every session |
| `SESSION_LOG.md` | Chronological session summaries | Append-only |
| `FINDINGS.md` | All bugs, UX issues, open questions | Append during session |
