---
name: closeout
description: "Runs the end-of-engagement closeout sequence for a PS engagement. Produces three outputs in order: an Executive Summary deck (customer-facing PPTX), an internal Retrospective (Google Doc), and a Customer Story (Google Doc for case study pipeline). Use when a Delivery Specialist is wrapping up a MOST or TAM engagement and needs to document outcomes, capture learnings, and produce a shareable record of the engagement's impact. Trigger when the user says things like 'close out the engagement for [customer]', 'we're wrapping up with [customer]', 'create the closeout materials for [customer]', 'the engagement with [customer] is ending', 'generate the exec summary for [customer]', or 'write up the customer story for [customer]'."
---

# Engagement Closeout Skill

This skill runs the full end-of-engagement closeout sequence. It draws from the Engagement Brain, Engagement Plan, Gong call data, and a structured IA interview to produce three outputs: a customer-facing Executive Summary deck, an internal Retrospective, and an external Customer Story for the case study pipeline.

The Executive Summary is always generated first. The Retrospective and Customer Story are then generated in parallel, as neither depends on the other — both only need the context established by the Exec Summary.

---

## Reference files

- `references/exec-summary-structure.md` — Slide-by-slide spec for the Executive Summary PPTX.
- `references/retro-template.md` — Internal retrospective format and section guidance.
- `references/customer-story-template.md` — External customer story structure for the case study pipeline.

All three reference files are always needed. They are loaded in Phase 0 before any other work begins.

---

## Phase 0: Pre-load reference files

Before doing anything else — before asking the IA which engagement to close out, before querying Gong, before any interview questions — read all three reference files in parallel:

- `references/exec-summary-structure.md`
- `references/retro-template.md`
- `references/customer-story-template.md`

Do not wait for one to complete before starting the others. All three are always required, and loading them now eliminates mid-execution delays later.

Once all three are loaded, proceed immediately to Phase 1.

---

## Phase 1: Load engagement context

Ask the IA: *"Which engagement are we closing out?"*

Search Drive for the `_engagement_manifest` to locate:
- The **Engagement Brain** — customer context, stakeholders, outcomes, risks, timeline
- The **Engagement Plan** — workstreams, phases, hours, milestones, change log

Read both documents and extract:
- Customer name, engagement type (MOST / TAM), start and end dates
- All workstreams: name, phase, status, outcome, estimated vs. actual hours (where noted)
- Desired outcomes from kick-off (what was promised)
- Outcomes achieved (what was delivered — look for completion notes in the Plan and Brain)
- Key stakeholders: champion, economic buyer, technical lead
- Miro team: IA, AE, CSM
- Any risks or blockers encountered and how they were resolved
- Total hours consumed vs. budgeted
- Timeline and milestones — were they met?

Flag any gaps where the Plan or Brain doesn't have clear outcome data — the IA interview in Phase 2 will fill these.

---

## Phase 2: Gong pull and IA interview (run simultaneously)

The Gong query and the IA interview are fully independent. Run them simultaneously: present the interview questions to the IA immediately after context is loaded, and execute the Gong query while the IA is answering. Both must be complete before output generation begins.

### Gong pull (runs in background while IA answers)

Query Gong via Snowflake using the customer/account name as the filter key. Pull data across the full engagement window (start date to present), scoped to the **10–15 most relevant calls**. Prioritize:
- The kick-off call
- Calls where stakeholder sentiment was notably strong (positive or negative)
- The final 3–5 calls before closeout

Do not attempt to process every call in the window — target the highest-signal subset by recency and call length.

Extract the following specifically for closeout use:
- **Customer quotes** — direct language from the customer about impact, value, or satisfaction. These are gold for the Executive Summary and Customer Story.
- **Milestone moments** — calls where a deliverable was accepted, a goal was confirmed achieved, or a stakeholder expressed strong positive reaction
- **Challenges surfaced** — recurring blockers, friction points, or moments of tension (for the Retro)
- **Sentiment trend** — did customer engagement and enthusiasm increase, decrease, or stay flat over the engagement?
- **Expansion signals** — any customer language suggesting appetite for more work with Miro PS

If no Gong data is available, note this and proceed. The IA interview will compensate.

### IA interview (presented immediately after Phase 1)

Collect the following in two exchanges — not seven sequential questions.

**Exchange 1 — use AskUserQuestion with two structured questions:**

Question 1: *"Is this customer willing to be a reference or participate in a case study?"*
Options:
- Yes — open to case study
- Yes — reference calls only
- Not yet — revisit later
- No

Question 2: *"What's the overall engagement outcome?"*
Options:
- Exceeded goals
- Met goals
- Partially delivered
- Significantly short of goals

**Exchange 2 — send as a single plain-text message with three grouped questions:**

> *"Three quick questions to shape the closeout materials:*
> *1. What's the single biggest win or impact from this engagement — in one sentence?*
> *2. Is there a specific moment or quote from the customer that captured the value?*
> *3. What would you do differently if you ran this engagement again?"*

Store all answers. Where an IA answer contradicts or updates something from the Brain or Plan, trust the IA's account — they were in the room.

Once both the IA interview answers and the Gong pull are complete, confirm:
> *"Thanks — I have everything I need. Generating the three closeout outputs now: Executive Summary first, then Retrospective and Customer Story."*

---

## Phase 3: Generate all three outputs

Generate the outputs without pausing between them. The Executive Summary must be completed first since its context informs the others. Once the Exec Summary is done, generate the Retrospective and Customer Story in parallel. All three outputs are always produced in full — none are skipped.

Present all three in the Phase 4 summary and invite the IA to flag any revisions at that point.

### Executive Summary deck

Use the spec loaded from `references/exec-summary-structure.md`.

Use the `pptx` skill to create a deck titled `[Customer Name] — Engagement Summary — [YYYY-MM].pptx` and save it to the engagement's `00_Admin` folder in Drive.

Build the slides following the reference spec. The deck is **customer-facing** — use clear, confident language, the customer's own words where possible, and focus on outcomes and impact rather than process. Avoid internal jargon.

Once the Exec Summary is complete, proceed immediately to generating the Retrospective and Customer Story in parallel — do not pause or request IA review at this stage.

### Retrospective (parallel with Customer Story)

Use the template loaded from `references/retro-template.md`.

Create a Google Doc titled `Engagement Retrospective — [Customer Name] — [YYYY-MM]` in the engagement's `00_Admin` folder in Drive.

The Retro is **internal only** — write candidly. The IA's honest observations about what worked, what didn't, and what to carry forward are more valuable than a polished summary. Pull specific examples from the Gong signals and IA interview answers where relevant.

### Customer Story (parallel with Retrospective)

Use the template loaded from `references/customer-story-template.md`.

Create a Google Doc titled `Customer Story — [Customer Name] — [YYYY-MM]` in the engagement's `00_Admin` folder in Drive.

The Customer Story is **externally shareable** — written for a marketing or case study audience. It should tell a clear before/after narrative: who the customer is, what challenge they faced, what Miro PS did together with them, and what changed as a result. Pull direct customer quotes from Gong where available. Avoid internal PS terminology.

Note the customer's reference willingness (from Exchange 1 of the IA interview) clearly at the top of the document so the AE and marketing team know what's been approved.

---

## Phase 4: Confirmation summary

Once all three outputs are complete:

```
✅ Closeout complete for [Customer Name] ([Engagement Type])

📊 Executive Summary deck: [link]
   → Customer-facing. Review before sharing.

📝 Retrospective: [link]
   → Internal only.

📖 Customer Story: [link]
   → [Reference status: "Customer is open to case study — contact [Name]" or "Reference status TBD"]

All files saved to 00_Admin in the engagement Drive folder.

Recommended next steps:
• Share the Executive Summary with [Champion Name] as a close-out deliverable
• Share the Retrospective with [AE Name] and [CSM Name] for account handoff context
• Forward the Customer Story to marketing if reference approval is confirmed
• Log the engagement as complete in Salesforce (if applicable)
```

Then ask: *"Is there anything you'd like to adjust in any of the three outputs?"*

---

## Error handling

- **If Gong data is unavailable:** Proceed without it. Note in the Customer Story that quotes are paraphrased from IA recollection rather than verbatim transcript.
- **If the Engagement Plan shows incomplete workstreams:** Surface this to the IA in interview Exchange 2 (question 1) rather than assuming. Let the IA characterize what was and wasn't delivered.
- **If the pptx skill is unavailable:** Create the Executive Summary as a Google Doc with clearly labeled slide sections instead.
- **If Drive save fails for any output:** Save to the working directory, provide a direct link, and include instructions to move the file to the engagement folder.
- **If the IA skips an interview question:** Generate the output with what's available. Note any gaps with `[IA to confirm]` placeholder text rather than fabricating content.
- **If fewer than 10 relevant Gong calls exist:** Process all available calls rather than enforcing the 10–15 target. Note the call count in the Retro for transparency.
