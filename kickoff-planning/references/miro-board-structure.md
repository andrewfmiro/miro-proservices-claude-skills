# Miro Kick-Off Board Structure

This file defines how to populate an existing Miro board with kick-off content using Miro MCP tools. The DS provides the board URL in Phase 2 — this skill adds structured content to that board rather than creating a new one.

Each section maps directly to one agenda item in the 60-minute kick-off session.

---

## Before You Start

**Required:** Call `layout_get_dsl` before using `layout_create`. This returns the current DSL format specification that `layout_create` requires. Do not attempt to write DSL without first reading this spec.

**Board URL pattern:** The DS-provided URL will look like:
`https://miro.com/app/board/uXjVOakxTk0=`

To place content inside a specific frame after it's created, append the frame item ID:
`https://miro.com/app/board/uXjVOakxTk0=/?moveToWidget=<frame_item_id>`

**Coordinate system:** Without a frame target, x/y are board-absolute (0,0 = board center). With a frame target via `moveToWidget`, x/y are relative to the frame's top-left corner.

**Build order:**
1. Create all 6 frames first using `layout_create` (frames must exist before content is placed inside them)
2. Add content inside each frame using `doc_create` and `table_create` with the `?moveToWidget=<frame_id>` URL pattern
3. Leave all interactive zones empty

---

## Frame Layout

Create 6 frames arranged horizontally left-to-right, spaced ~200px apart. Suggested starting x position for each frame:

| Frame # | Title | Suggested x (board-absolute) | Width | Height |
|---|---|---|---|---|
| 1 | Welcome & Introductions | -3000 | 1200 | 900 |
| 2 | Why We're Here | -1600 | 1200 | 900 |
| 3 | Engagement Plan Overview | -200 | 1600 | 900 |
| 4 | Ways of Working | 1600 | 1200 | 900 |
| 5 | Stakeholder Alignment | 3000 | 1200 | 900 |
| 6 | Open Questions & Next Steps | 4400 | 1200 | 900 |

Use `layout_create` with the DSL spec from `layout_get_dsl` to create all 6 frames in a single call. After creation, capture each frame's item ID from the response — these are needed for the `?moveToWidget=` URLs in subsequent steps.

---

## Section 1: Welcome & Introductions
**Agenda item:** Welcome & Introductions (5 min)
**Frame:** Frame 1

**Content to create inside this frame:**

**1a — Session header (doc_create):**
```
# [Customer Name] — Engagement Kick-Off
**[YYYY-MM-DD] | [Time + Timezone] | [MOST / TAM]**

Welcome! This board is our shared workspace throughout the engagement.
Today we'll use it to align on the plan and capture what matters most to you.
```

**1b — Attendee table (table_create):**
- Table title: "Who's in the Room"
- Columns: Name (text), Role / Title (text), Team (select: "Miro" #4262FF, "Customer" #F2C94C)
- Pre-fill rows with all known attendees (Miro team + customer attendees from Phase 2)
- Leave 2–3 blank rows for additions

Place below the header doc at y offset ~200px from the header.

**Interactive zone:** Leave one labeled empty area below the table. Add a small doc widget:
> *"Anyone we missed? Add your name and role here."*

---

## Section 2: Why We're Here
**Agenda item:** Why We're Here (10 min)
**Frame:** Frame 2

**Content to create inside this frame:**

**2a — Section header (doc_create):**
```
# Why We're Here
## What [Customer Name] is working toward
```

**2b — Outcome cards (doc_create, one per outcome):**
For each desired outcome from the Engagement Brain (typically 3–4), create a doc widget with:
```
### [Outcome Title]
[1–2 sentence description using the customer's own language from the Engagement Brain]
```

Use the customer's words, not Miro's. Stack outcome docs vertically within the frame.

**2c — Success statement (doc_create):**
Place at the bottom of the frame.

- **MOST:** `> **Success looks like:** At the end of this engagement, [Customer Name] will have [specific deliverable or capability].`
- **TAM:** `> **Success looks like:** Twelve months from now, [Customer Name] will be [transformation vision from Engagement Brain].`

**Interactive zone:** A doc widget at the bottom right of the frame:
> *"Anything to add? What else would make this engagement a success for you?"*

Leave the area below this widget empty for live sticky note additions.

---

## Section 3: Engagement Plan Overview
**Agenda item:** Engagement Plan Overview (15 min)
**Frame:** Frame 3 (wider — 1600px to accommodate the timeline)

**Content to create inside this frame:**

**3a — Section header (doc_create):**
- **MOST:** `# Engagement Plan Overview\n## What We'll Build Together`
- **TAM:** `# Engagement Plan Overview\n## Your Transformation Roadmap`

**3b — Plan timeline table (table_create):**
- Table title: "Engagement Plan — [Customer Name]"
- Columns:
  - Phase (text) — e.g., "Q1: Foundation"
  - Workstream (text)
  - Expected Outcome (text)
  - Hours (text)
  - Status (select: "Planned" #C4C4C4, "In Progress" #4262FF, "Complete" #27AE60)
- Pre-fill all rows from the Engagement Plan:
  - One row per workstream
  - Group by phase in the Phase column (repeat the phase label for each workstream within it)
  - Use the exact workstream names and outcome language from the Plan
  - Leave Status as "Planned" for all rows

**3c — Totals summary (doc_create):**
Place below the table:
```
**Total scope:** [X] hrs across [N] quarters
**Start:** [Start Date] → **Expected end:** [End Date]
```

**Interactive zone:** A doc widget in the lower-right corner:
> *"Questions about the plan? Add them here — we'll work through them together."*

Leave the area below empty for live sticky notes.

---

## Section 4: Ways of Working
**Agenda item:** Ways of Working (10 min)
**Frame:** Frame 4

**Content to create inside this frame:**

**4a — Section header (doc_create):**
```
# Ways of Working
## How We'll Work Together
```

**4b — Meeting cadence table (table_create):**
- Table title: "Meeting Cadence"
- Columns: Meeting (text), Frequency (text), Purpose (text), Owner (text)
- Pre-fill rows:

| Meeting | Frequency | Purpose | Owner |
|---|---|---|---|
| Working Session | Weekly / Bi-weekly | Delivery & progress | DS |
| Status Update | Weekly | Progress summary via Slack + Drive | DS |
| Stakeholder Check-in | Monthly | Alignment + escalation | DS + AE |
| Quarterly Review | Quarterly | Health check + plan refresh | DS + CSM |

**4c — Communication norms (doc_create):**
Place below the cadence table:
```
## Communication
- **Primary channel:** Slack — [dealroom channel name]
- **Status updates:** Fridays via Slack + Drive
- **Urgent items:** Direct Slack to DS
- **All documents:** [Drive folder URL]
```

**Interactive zone:** A doc widget at the bottom:
> *"Any preferences on meeting frequency or communication style? Let us know."*

---

## Section 5: Stakeholder Alignment
**Agenda item:** Stakeholder Alignment (10 min)
**Frame:** Frame 5

**Content to create inside this frame:**

**5a — Section header (doc_create):**
```
# Stakeholder Alignment
## Who's Involved and How
```

**5b — Miro team doc (doc_create):**
```
## Miro Team
| Name | Role | Responsibilities |
|---|---|---|
| [DS Name] | Delivery Specialist | Day-to-day delivery, working sessions, status updates |
| [AE Name] | Account Executive | Commercial relationship, escalation point |
| [CSM Name] | Customer Success Manager | Adoption, health, renewal |
```

**5c — Customer team doc (doc_create):**
```
## [Customer Name] Team
| Name | Title | Role in Engagement | Contact For |
|---|---|---|---|
| [Name] | [Title] | [Champion / Economic Buyer / Technical Lead / etc.] | [Area] |
```
Pre-fill all known stakeholders from the Engagement Brain. Include one blank row at the end.

**5d — Role legend (doc_create), small, placed in lower corner:**
```
**Role guide:** Champion = day-to-day partner | Economic Buyer = approves scope/budget |
Technical Lead = owns systems access | Stakeholder = informed on progress
```

**Interactive zone:** A doc widget with an open area below:
> *"Anyone missing from this list? Add them here."*

---

## Section 6: Open Questions & Next Steps
**Agenda item:** Open Questions & Next Steps (10 min)
**Frame:** Frame 6

This section has two sub-areas side by side within the frame.

**6a — Left sub-area: Open Questions**

Header doc:
```
# Open Questions
*Drop questions here as they come up — we'll address each one.*
```

If the Engagement Plan has any flagged open questions or assumptions, add them as individual doc widgets before the session. Otherwise leave this area completely empty.

The DS adds content live during the session.

**6b — Right sub-area: Next Steps**

Header doc:
```
# Next Steps
```

Next steps table (table_create):
- Table title: "Next Steps"
- Columns:
  - Action (text)
  - Owner (select: "DS" #4262FF, "Customer" #F2C94C, "AE" #9B51E0, "CSM" #27AE60)
  - By When (text)
- Pre-fill 2–3 known actions (e.g., "Share Miro board access with full team", "Confirm [stakeholder] availability for first working session")
- Leave 4–5 blank rows for live session capture

**6c — Post-session note (doc_create), placed at very bottom of frame:**
```
> DS will send a Slack follow-up within 24 hours with links to this board, the Drive folder, and a recap of today's next steps.
```

---

## Color and Style Guidance

Apply consistently across all sections:
- **Frame backgrounds:** White or very light grey
- **Pre-populated doc blocks:** White background, standard Miro text
- **Interactive zone labels:** Light yellow background (#FFF9C4) — signals "this is for you to fill in"
- **Miro team elements:** Miro blue (#4262FF) as accent
- **Customer team elements:** Warm amber (#F2C94C) as accent
- **Status indicators:** Grey = Planned, Blue = In Progress, Green = Complete

---

## MCP Tool Reference

| Task | MCP Tool |
|---|---|
| Create all frames | `layout_create` (after calling `layout_get_dsl`) |
| Add narrative/text blocks | `doc_create` with `miro_url` pointing to board + `?moveToWidget=<frame_id>` |
| Add structured tables | `table_create` with `miro_url` pointing to board + `?moveToWidget=<frame_id>` |

**If any MCP call fails:** Note the failure, continue with the remaining sections, and include a clear list of what was not built in the Phase 4 summary so the DS can add those sections manually.
