# Update Summary Templates

Use this file in Phase 6 of the Evolve/Update Project Plan skill to format the Slack post and the Change Log entry added to the Engagement Plan.

---

## Slack Summary — Manual Mode

Post this to the Slack dealroom after a DS-initiated plan update. Keep it concise — readable in under 60 seconds.

```
📋 *Engagement Plan Update — [Customer Name]*
_[YYYY-MM-DD] | [MOST / TAM] | Updated by DS_

*What changed:*
• [Change 1 — 1 sentence: what changed and why]
• [Change 2]
• [Change 3]
[Omit bullet if nothing in that category changed]

*Plan status:*
[One sentence on overall engagement health — e.g., "Engagement is on track. Q1 workstreams are complete; Q2 is underway."]

*Hours:*
[X] hrs used of [Y] hrs total ([Z]% consumed) — [on pace / slightly ahead / behind pace]

*Watch items:*
⚠️ [Any yellow/red signals to flag — risks, blockers, open questions. Omit section if none.]

📄 [Engagement Plan — updated]([Drive link])
🧠 [Engagement Brain — updated]([Drive link])
```

---

## Slack Summary — Scheduled Mode (Changes Found)

Post this when the scheduled health check detects changes.

```
🔄 *Scheduled Plan Health Check — [Customer Name]*
_[YYYY-MM-DD] | Auto-generated_

*Health status: [🟢 Green / 🟡 Yellow / 🔴 Red]*
[One sentence summary of overall engagement health]

*Auto-applied updates:*
• [Minor change 1]
• [Minor change 2]
[List only what was automatically applied. Omit section if none.]

*Needs your review:* _(structural changes — not yet applied)_
• [Structural change 1 — what was detected and why it may need a plan update]
• [Structural change 2]
[Omit section if no structural changes found. If present, DS must invoke the skill manually to apply these.]

*Hours:*
[X] hrs used of [Y] hrs total ([Z]% consumed)

*Top watch item:*
⚠️ [Single most important thing the DS should act on. Omit if health is Green.]

📄 [Engagement Plan]([Drive link]) | 🧠 [Engagement Brain]([Drive link])
_To apply structural changes: run the Evolve Plan skill for [Customer Name]_
```

---

## Slack Summary — Scheduled Mode (No Changes)

Post this when the health check finds nothing material to update.

```
✅ *Plan Health Check — [Customer Name]*
_[YYYY-MM-DD] | Auto-generated_

No material changes detected. Plan is current.

*Hours:* [X] of [Y] hrs used ([Z]%)
*Status:* All workstreams on track for [current phase]
*Next check:* [date of next scheduled run]
```

---

## Change Log Entry — Engagement Plan

Append this block at the bottom of the Engagement Plan document each time the skill runs and applies updates. This creates a running audit trail.

```
---
### Change Log

**[YYYY-MM-DD]** — _[Manual update / Scheduled health check]_
- [Change 1: what changed and brief reason]
- [Change 2]
- [Change 3]
Hours at update: [X] used / [Y] total
```

If a Change Log section already exists, append the new entry below the most recent one. Do not rewrite previous entries.

---

## Formatting rules

- Keep Slack posts to 10 lines or fewer where possible
- Use plain language — these posts are read by AEs and CSMs too, not just DSs
- Never paste raw data or long lists into Slack — summarize
- Always link to both updated Drive docs at the bottom of every post
- If the health status is Red, consider @mentioning the AE in the Slack post: *"@[AE Name] — flagging this for visibility."*
