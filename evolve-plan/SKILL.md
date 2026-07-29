---
name: evolve-plan
description: "Updates and course-corrects a PS engagement plan based on recent delivery activity, Gong call signals, and IA input. Use this skill when an Innovation Architect needs to update the engagement plan mid-engagement, adjust workstreams or phasing, reflect scope changes, or run a periodic health check. Trigger when the user says things like 'update the plan for [customer]', 'something has changed with [customer]', 'run a plan health check', 'we need to adjust scope for [customer]', 'the customer wants to add/remove [workstream]', or 'help me course correct this engagement'. Also runs automatically on a monthly or end-of-quarter schedule as a health check."
---

# Evolve / Update Project Plan Skill

This skill keeps the engagement plan current as delivery progresses. It reads recent Gong call data to surface what has changed, compares signals to the current plan, and applies a two-tier update model: minor changes (hours, status, notes) are applied automatically; structural changes (adding or removing workstreams, re-phasing, total scope shifts) are surfaced to the IA for confirmation first.

Outputs: updated Engagement Plan doc, updated Engagement Brain, and a change summary posted to the Slack dealroom.

---

## Reference files

- `references/change-classification.md` — Gong signal tables, minor vs. structural change definitions, and classification logic.
- `references/update-summary-template.md` — Slack summary format and doc update structure.

Both files are always needed and are loaded in Phase 0 before any other work begins.

---

## Invocation modes

This skill runs in two modes depending on how it is triggered:

**Manual mode** (IA invokes directly): Interactive. The skill asks the IA for direction before pulling Gong data, presents findings, and confirms structural changes in a single batched exchange before applying them.

**Scheduled mode** (automated monthly/quarterly check): Runs autonomously. Always pulls Gong data without asking. If only minor changes are detected, applies them and posts a summary without waiting for input. If structural changes are detected, posts a draft summary to Slack flagged for IA review and does not apply structural updates until the IA confirms.

Detect the mode from context: if the IA initiated the conversation, use manual mode. If invoked by a scheduled task, use scheduled mode.

---

## Phase 0: Pre-load reference files

Before doing anything else, read both reference files in parallel:
- `references/change-classification.md`
- `references/update-summary-template.md`

Do not wait for one to finish before starting the other. Both are always needed regardless of mode or what the IA tells you in Phase 1. Loading them now eliminates latency later.

---

## Phase 1: Load engagement context and get direction (manual mode) / Load context (scheduled mode)

**In manual mode:**

Ask the IA: *"Which customer engagement are we updating?"* Then, once the customer is identified, load the engagement context (see below) and immediately ask a single follow-up question using AskUserQuestion:

> *"How would you like to update the plan?"*
> - **A** — Walk me through recent Gong signals — pull the data
> - **B** — I know what changed — tell me directly
> - **C** — Run a general health check on the plan

Use the IA's answer to determine whether Phase 2 runs:
- **Option A or C** → proceed to Phase 2 (Gong pull)
- **Option B** → skip Phase 2 entirely; ask the IA to describe what changed, then proceed directly to Phase 3 using that input

If the IA chooses Option B, also ask: *"Anything else that's shifted — new priorities, stakeholder changes, anything that felt off recently?"* Capture everything before moving on. The IA's direct input replaces the Gong pull and should be treated as the primary signal source for Phase 3.

**In scheduled mode:**

Skip the direction question entirely. The customer name is passed as a parameter by the scheduled task. Load context silently and proceed directly to Phase 2.

---

**Loading engagement context (both modes):**

Search Drive for the `_engagement_manifest` to get file IDs for:
- The **Engagement Brain** — current customer context, stakeholders, risks, open questions
- The **Engagement Plan** — current workstreams, phasing, hours, milestones

Read both documents and extract:
- Current plan version and last-updated date
- Workstream list with phase, status, estimated hours, and outcomes
- Total hours budget and hours consumed to date (if noted in the Brain)
- Known risks, blockers, and open questions
- Engagement type (MOST / TAM)

Also note: when was this plan last updated? If it has not been updated in more than 6 weeks, flag that as a health signal.

If the engagement manifest is not found, ask the IA to confirm the customer name or provide the Drive folder link directly before proceeding.

---

## Phase 2: Pull Gong signals

**Runs in:** Scheduled mode always. Manual mode only if the IA chose Option A or C in Phase 1.

**Skip this phase entirely** if the IA chose Option B in Phase 1.

Use the Snowflake MCP to query recent Gong call data for this account. Filter by the customer/account name as the key. Pull data from the last 30 days (or since the last plan update date, whichever is more recent).

From the Gong data, extract:
- Topics discussed across recent calls
- Any explicit mentions of scope, workstreams, timelines, or deliverables
- Commitments or promises made by the IA or customer stakeholders
- Concerns, blockers, or dissatisfaction signals raised by the customer
- New stakeholders who appeared on calls but may not be in the Engagement Brain
- Any references to expanding or reducing the engagement

If no Gong data is found for the account in the relevant window, note this and proceed to Phase 3 relying on the IA's direct input.

---

## Phase 3: Identify and classify changes

Using `references/change-classification.md` (already loaded in Phase 0), compare all available signals — Gong data, IA direct input, or both — against the current plan to identify what has changed or needs attention.

Organize findings into two categories:

**Minor changes (will be applied automatically):**
- Workstream status updates (e.g., "In Progress", "Complete", "Delayed")
- Hour estimate adjustments of ±10 hrs or less within an existing workstream
- New notes, observations, or context to add to the Engagement Brain
- Stakeholder contact updates (new email, title change)
- Open question updates (resolved or newly surfaced)
- Risk updates (new risk identified, existing risk resolved)

**Structural changes (require IA confirmation):**
- Adding a new workstream not currently in the plan
- Removing or significantly descoping an existing workstream
- Moving workstreams between phases/quarters
- Total hours changes greater than 10% of the current budget
- Changing the primary framework or engagement focus
- Significant stakeholder change (champion departure, new economic buyer)

In manual mode: if the IA chose Option A or C (Gong was pulled), do not ask an additional open-ended question here — the direction question in Phase 1 already captured the IA's context. Only ask a follow-up if a specific Gong signal is ambiguous and the IA's intent is genuinely unclear.

---

## Phase 4: Confirm structural changes

**Skip this phase if no structural changes were identified.**

**In manual mode:**

Present all structural changes in a single message. Do not ask for approval one at a time. Use this format:

```
I've identified [N] structural change(s) that need your sign-off before I update the plan.

Reply with the numbers you approve — e.g. "approve 1, 3 / skip 2":

1. [Change description]
   Why: [Signal from Gong or IA input that triggered this]
   Impact: [How it affects scope, hours, or phasing]

2. [Change description]
   Why: [Signal from Gong or IA input that triggered this]
   Impact: [How it affects scope, hours, or phasing]

...
```

Wait for a single response. Parse it to separate approved changes from skipped ones. Accept variations like "approve all", "skip 2", "yes to 1 and 3", "do 1 only". Store approved changes and rejected changes separately. Only apply approved ones in Phase 5.

**In scheduled mode:**

Do not apply structural changes automatically. Add them to the Slack summary as a clearly flagged "Needs Your Review" section. The IA must invoke the skill manually to apply structural changes.

---

## Phase 5: Apply updates

Using `references/update-summary-template.md` (already loaded in Phase 0), apply all changes simultaneously where possible. Do not update one document and then the other sequentially — make updates to both the Engagement Plan and the Engagement Brain in parallel.

**Engagement Plan updates:**
- Update workstream status fields (Minor)
- Adjust hour estimates where changed (Minor)
- Add, remove, or re-phase workstreams (Structural — approved only)
- Update the Total Hours Summary table
- Update the version line and last-updated date at the bottom of the document
- Add a brief "Change Log" entry at the bottom of the plan:
  ```
  [YYYY-MM-DD] — [Summary of what changed and why, 1–2 sentences]
  ```

**Engagement Brain updates:**
- Add new notes or context to the relevant section (Current Priorities, Risks & Blockers, Open Questions, Stakeholder table, etc.)
- Update any outdated information surfaced by Gong signals or IA input
- Update Timeline & Milestones if phasing changed
- Do not rewrite the Brain wholesale — make surgical, additive updates

Both document updates and the Phase 6 Slack post can be initiated in parallel once changes are ready. Confirm all documents were saved successfully before concluding.

---

## Phase 6: Post Slack summary

Post a structured change summary to the Slack dealroom channel for this engagement. Use the format from `references/update-summary-template.md` (already loaded in Phase 0).

The summary should be concise — readable in under 60 seconds. It serves as a team-facing record of what changed and why, not a detailed report.

In scheduled mode: if no changes were found, still post a brief health check confirmation:
> *"[Customer Name] plan health check — [date]. No material changes detected. Plan is current. Next check: [date]."*

---

## Error handling

- **If Gong returns no data:** Proceed with IA input only. Note in the summary that Gong data was unavailable for the period.
- **If Drive update fails for either document:** Note which document failed, provide the change content as text in the conversation so the IA can apply it manually.
- **If Slack post fails:** Output the summary in the conversation and ask the IA to post it manually to the dealroom.
- **If the engagement manifest is not found:** Ask the IA to confirm the customer name or provide the Drive folder link directly.
