---
name: engagement-planning
description: "Generates a tailored PS engagement plan for MOST or TAM engagements. Use this skill when a Delivery Specialist needs to build or update an engagement plan, select the right delivery frameworks and workstreams, estimate hours, or phase work across quarters. Trigger when the user says things like 'build the engagement plan for [customer]', 'what workstreams should we run for [customer]', 'help me plan this MOST engagement', 'create a project plan for [customer]', 'what should we focus on for [customer]', or 'I need to scope the work for this TAM'. Also use proactively after Engagement Setup is complete — the natural next step is always to build the plan."
---

# Engagement Planning Skill

This skill generates a structured, customer-specific engagement plan by combining three inputs: the customer's context (from the Engagement Brain), the Discovery Framework logic (which maps customer signals to the right service areas), and the PS Framework Library (which defines the actual workstreams and activities available).

The output is a complete engagement plan document saved to the customer's Drive folder — ready to review with the customer at kick-off.

---

## Reference files

All three reference files are pre-loaded in Phase 0 and remain available throughout the skill execution. Do not re-read them in later phases.

- `references/discovery-mapping.md` — Pain point signal tables, value area diagnostics, and framework selection logic.
- `references/framework-library.md` — All 5 delivery frameworks with workstreams, activities, and hour ranges.
- `references/plan-template.md` — Output document structure.

---

## Phase 0: Pre-load all reference files

**Before doing anything else**, read all three reference files in parallel:

- `references/discovery-mapping.md`
- `references/framework-library.md`
- `references/plan-template.md`

All three are always needed regardless of customer context. Load them now so no phase is blocked waiting on a file read. Once all three are loaded, proceed immediately to Phase 1.

---

## Phase 1: Load customer context

Retrieve the customer's engagement context. Try Drive first; fall back to asking the IA directly.

**Option A — Drive (preferred):** Ask the IA: *"What is the customer name for this engagement?"* Then search Drive for the `_engagement_manifest` doc to get the Engagement Brain file ID. Read the Engagement Brain to extract:
- Engagement type (MOST or TAM)
- Desired customer outcomes
- Known pain points or current Miro usage context
- Stakeholders and their roles
- Org size and Miro license count
- Engagement start date and total hours budget (if known)

**Option B — Direct intake (fallback):** If no Engagement Brain exists yet, ask the IA in two batches — do not ask more than two rounds of questions:

- **Batch 1:** "What customer is this for, what type of engagement (MOST/TAM), and what outcomes are they trying to achieve?"
- **Batch 2:** "What pain points came up in discovery, who are the key stakeholders, and what's the hours budget and duration?"

If the engagement type is not known and needs to be asked separately, use the AskUserQuestion tool with options: MOST, TAM, One-Time Service.

Once you have context from either option, confirm back: *"Got it — I'll build the engagement plan for [Customer Name] ([Type]). Analyzing the right frameworks and workstreams now."* Then proceed immediately to Phase 2 — do not pause for review.

---

## Phase 2: Score signals and select workstreams

This phase runs fully internally. Do not output a scoring table to chat or pause for the IA to review. Complete scoring, framework selection, and workstream selection in one continuous step, then carry the reasoning forward into the plan document.

**Signal scoring (internal):**

Using the customer context and the signal tables in `references/discovery-mapping.md`, score each of the four MOST value areas:

| Value Area | Score (0–3) |
|---|---|
| A. Implementation & Account Structure | |
| B. Integrations & Extensibility | |
| C. Use Case & Experience Design | |
| D. Change Management & Enablement | |

A score of 3 means multiple strong signals; 0 means no signals. Document the scoring rationale internally — it will surface in the "Why This Plan" narrative in the final document, not as a chat checkpoint.

**Framework selection:**

Use the framework selection guide in `references/discovery-mapping.md` to identify which of the 5 delivery frameworks best fits the customer's top-scoring value areas and desired outcomes. A customer can span 1–2 frameworks; rarely more.

**Workstream selection:**

From the selected framework(s), choose the workstreams most relevant to this customer's context using `references/framework-library.md`. Apply the following guardrails:

**For MOST engagements (60 hrs/quarter):**
- Select 2–3 workstreams per quarter
- Use hour estimates toward the **minimum** end of each range unless variance factors apply
- Total per quarter must not exceed 60 hours
- Prioritize workstreams that deliver visible, early value — this builds momentum

**For TAM engagements (ongoing, larger budget):**
- Select 4–6 workstreams across the engagement
- Use hour estimates toward the **mid-to-maximum** range
- Plan in phases (foundational → build → optimize/scale)
- Include at least one quarterly review/governance workstream for continuity

For each selected workstream, note:
- Workstream name and expected outcome
- Key activities to include (select from the framework library; not all activities are always needed)
- Estimated hours (use the library's range as the starting point, then apply variance reasoning)
- Primary role(s) needed (IC, TA, IA)
- Relevant stakeholders from the customer context

Once workstreams are selected, proceed immediately to Phase 3.

---

## Phase 3: Phase the work

Structure the selected workstreams into a phased delivery plan.

**MOST phasing (typically 2–4 quarters):**
- Q1: Foundational work — assessment, governance, discovery, environment cleanup
- Q2: Build — templates, integrations, core deliverables
- Q3+: Scale & optimize — rollout, change management, quarterly reviews

**TAM phasing (typically 4+ quarters):**
- Phase 1 (Q1–Q2): Establish foundation — governance, quick wins, stakeholder alignment
- Phase 2 (Q2–Q3): Transform — core workstream delivery, workshops, build-out
- Phase 3 (Q3+): Scale & sustain — change management, adoption, quarterly optimization cycles

For each phase, capture:
- Which workstreams are active
- Estimated hours for the phase
- Milestone or success indicator at phase end

Once phasing is complete, proceed immediately to Phase 4.

---

## Phase 4: Generate plan document and confirm

Create the plan document and present the confirmation summary in a single continuous flow — do not create the document, pause, then present separately.

**Create the document:**

Using `references/plan-template.md` (already loaded in Phase 0), create a Google Doc in the engagement's `00_Admin` folder titled:
`Engagement Plan — [Customer Name] — [YYYY-MM]`

Populate the document using the template structure. The plan should read as if written by an experienced IA who understands the customer — not like a generated template. Specifically:
- Use the customer's actual language for pain points and outcomes (pulled from the Engagement Brain)
- Name specific stakeholders next to workstreams where relevant
- Include a "Why This Plan" narrative at the top (2–3 sentences explaining framework selection, value area scoring rationale, and priorities — this is where the Phase 2 scoring reasoning surfaces)
- Flag any workstreams with high variance (from the library's Variance Flag) with a note explaining what could change the estimate

After creating the doc, update the Engagement Brain's **Engagement Scope** and **Timeline & Milestones** sections to reflect the plan.

**Present the confirmation summary immediately after:**

```
✅ Engagement plan created for [Customer Name] ([Type])

📋 Plan: [link to Engagement Plan doc]

Selected frameworks: [Framework name(s)]

Workstreams:
• [Workstream 1] — [hrs] hrs — Q[X]
• [Workstream 2] — [hrs] hrs — Q[X]
• [Workstream 3] — [hrs] hrs — Q[X]
...

Total estimated hours: [X] hrs across [N] quarters

⚠️ High-variance items to watch:
• [Any workstreams with Variance Flag = Yes and significant range]

The Engagement Brain has been updated with scope and milestones.
```

Then ask: *"Does this match what you had in mind, or would you like to adjust anything?"*

Be ready to iterate — the IA may want to swap workstreams, adjust estimates, or reprioritize based on what they know about the customer.

---

## Error handling

**Engagement Brain not found:** Fall back to Option B direct intake (two-batch questions). Do not error out.

**Engagement type unknown:** If not surfaced from the Brain or the IA's initial message, use the AskUserQuestion tool with options: MOST, TAM, One-Time Service before proceeding.

**Hours budget not provided:** Default to MOST standard (60 hrs/quarter) and flag the assumption in the plan document's "Why This Plan" section. Ask the IA to confirm at the end.

**Reference file read failure:** If any of the three reference files fail to load in Phase 0, surface the error immediately and do not proceed. Ask the IA to verify the file path or check Drive permissions before retrying.

**Workstream selection exceeds hour limits:** If selected workstreams exceed the quarterly cap, automatically trim to the minimum hour estimates first, then remove the lowest-priority workstream if still over budget. Flag the adjustment in the confirmation summary.
