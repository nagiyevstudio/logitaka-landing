# Marcus Webb — Findings

> All bugs, UX friction, and open questions go here.
> Tag every entry: [BUG] [UX] [Q]
> Format: `[TAG-N] Session N — short description`

---

## Legend

| Tag | Meaning |
|-----|---------|
| `[BUG]` | Broken functionality — needs code fix |
| `[UX]` | Not broken but causes friction or confusion |
| `[Q]` | Open question — unclear if bug or design intent |

---

## Log

[UX-1] Session 1 — Onboarding archetype screen: "Founder / Business Owner" and "Freelancer / Solo" are both valid for Marcus's profile. No "Consultant" option exists — users who wear multiple hats have to pick the closest fit. Not a bug, worth noting for copy refinement.

[UX-2] Session 1 — Projects screen: system correctly suggested 3 project templates matching the Founder archetype (client × 2 + own business). Rename flow works cleanly. Quick-add tags (Health, Home, etc.) add a 4th project in one click — smooth.

[UX-3] Session 1 — Projects screen: subtitle descriptions under project names are still showing the original template text after renaming (e.g. NovaBrief still shows "Specific client, order, retainer, or deliverable"). Minor — but for a screencast, slightly confusing. Are descriptions editable here?


[UX-4] Session 1 — Pulse dashboard: Talk → tasks worked perfectly. All 5 items from voice dump correctly landed in right projects (Fix export bug → Archframe, Follow up with agency → Archframe, Send pricing page notes → NovaBrief, Write October changelog post → Archframe, Prep product roadmap review → NovaBrief). "What matters now" AI summary immediately useful — correctly flagged Nov 10 deadlines on day 1.

[~~BUG-1~~] RESOLVED — "Šatzau" = voice recognition artifact during dictation. Operator stumbled on "One-Man Stack" and the system picked up garbled audio as a project name. Not a data bleed. The project name is wrong but the structure is intact.

[~~BUG-2~~] RESOLVED — Plan shows "Pro" because Marcus is on a free trial period (up to ~$14.xx balance). Trial tier behaviour by design. Will upgrade to Premium when trial expires.


[UX-5] Session 1 — Archframe project page: Analytics Pulse shows 2/100 score immediately after onboarding. For a new user this reads as "you're doing terrible" rather than "not enough data yet". No empty-state message explaining why the score is low. Could discourage first-timers. Consider a "Getting started" state for projects < 24h old.

[UX-6] Session 1 — Archframe project page: Sidebar only shows "Šatzau" and "Archframe" — NovaBrief, One-Man Stack, Health are not visible. Either collapsed under a scroll, or projects weren't fully saved. Needs check.