---
name: kickoff-planning
description: "Prepares all materials for a PS engagement kick-off session. Creates three outputs: a Miro kick-off board, a facilitation guide (Google Doc), and a kick-off deck (.pptx). Use when an Innovation Architect is preparing to kick off a new MOST or TAM engagement and needs session materials ready. Trigger when the user says things like 'prepare the kick-off for [customer]', 'build the kick-off board for [customer]', 'I have a kick-off coming up with [customer]', 'create kick-off materials', 'get me ready for the kick-off', or 'set up the kick-off session'. Always use after Engagement Planning is complete — kick-off prep is the natural next step."
---

# Kick-Off Planning Skill

This skill prepares everything an Innovation Architect needs to run a confident, structured 60-minute kick-off session with a new customer. It produces three outputs — Miro board content, a facilitation guide, and a kick-off deck — all pre-populated with the customer's specific context from the Engagement Brain and Engagement Plan.

The outputs are designed to work together: the IA presents the deck, facilitates on the Miro board, and uses the facilitation guide as a private run-of-show.

---

## Reference files

- `references/facilitation-guide.md` — Full 60-minute agenda with run-of-show, timing, talking points, and MOST/TAM guidance. Pre-loaded in Phase 0.
- `references/miro-board-structure.md` — Section-by-section spec for populating the Miro board using MCP tools. Pre-loaded in Phase 0.

---

## Phase 0: Pre-load reference files

Before doing anything else, read both reference files in parallel:
- `references/facilitation-guide.md`
- `references/miro-board-structure.md`

Both files are always required. Loading them immediately avoids any delay later when generating outputs.

---

## Phase 1: Load engagement context

Ask the IA: *"Which customer are we preparing the kick-off for?"*

Then search Drive for the `_engagement_manifest` to get file IDs for:
- The **Engagement Brain** — for customer context, stakeholders, outcomes, org size
- The **Engagement Plan** — for selected workstreams, phasing, total hours, milestones

Read both documents and extract:
- Customer name, engagement type (MOST / TAM)
- Desired customer outcomes (verbatim where possible)
- Selected workstreams and their outcomes, grouped by phase/quarter
- Key customer stakeholders (name, title, role)
- Miro IA team members (IA, AE, CSM)
- Total engagement hours and duration

If no Engagement Brain or Plan exists yet, let the IA know: *"I couldn't find an Engagement Plan for [customer]. Would you like to run the Engagement Planning skill first, or provide the details directly?"*

---

## Phase 2: Confirm kick-off details

Collect session details in two exchanges — not five sequential questions.

**Exchange 1 — AskUserQuestion (session logistics):**

Use the AskUserQuestion tool with up to 4 questions:
- "What is the kick-off session date and time?" — options: This week, Next week, 2+ weeks out, I'll specify (Other)
- "Who from the Miro side will be in the room?" — options: IA only, IA + AE, IA + AE + CSM, Other

**Exchange 2 — Plain text follow-up (single message):**

After receiving the AskUserQuestion responses, send one message asking:

*"A few last details: [1] Who from [Customer Name] will be attending (names + titles — you can confirm or add to what's already in the Engagement Brain)? [2] Please share the Miro board URL where you'd like the kick-off content built (e.g. https://miro.com/app/board/uXjVOakxTk0=). [3] Anything specific you want to make sure we cover or avoid in this session?"*

Validate that the board URL follows the pattern `https://miro.com/app/board/[boardId]=` before proceeding.

Store all answers. You now have everything needed to build the three outputs.

---

## Phase 3: Create all three outputs

Initiate output creation as follows:

- **Phase 3a (Facilitation Guide)** and **Phase 3c (Kick-Off Deck)** are independent of each other and independent of the Miro board. Begin both simultaneously.
- **Phase 3b (Miro Board)** requires calling `layout_get_dsl` before `layout_create`. It may begin while 3a and 3c are completing, but must follow its own internal sequence.

Do not pause between outputs to ask for review. Generate all three, then present the confirmation summary in Phase 4.

---

### Phase 3a: Create the facilitation guide

Using the content already loaded from `references/facilitation-guide.md` in Phase 0, create a Google Doc titled `Kick-Off Facilitation Guide — [Customer Name]` in the engagement's `00_Admin` folder.

Populate the guide by substituting customer-specific content into every section:
- Replace all `[Customer Name]` placeholders with the actual customer name
- Fill in the goals and outcomes from the Engagement Brain using the customer's own language
- Insert the actual workstreams and phases from the Engagement Plan in the Session 3 section
- Name specific stakeholders in sections where audience awareness matters
- Add any IA-specific notes from Phase 2 Exchange 2 into the "Special Considerations" section at the top

Adjust emphasis based on engagement type:
- **MOST:** In Session 2 (Why We're Here), emphasise the specific scope and Q1 deliverables. Frame success as "what we'll have built by the end of this engagement."
- **TAM:** In Session 2, emphasise the transformation journey and long-term vision. Frame success as "what this organisation will look like 12 months from now."

---

### Phase 3b: Populate the Miro kick-off board

Using the content already loaded from `references/miro-board-structure.md` in Phase 0, populate the customer's Miro board with kick-off content using the Miro MCP tools (`layout_create`, `doc_create`, `table_create`).

**Before building:** Call `layout_get_dsl` first to retrieve the current DSL format specification — this is required before using `layout_create`.

Use the board URL provided in Phase 2 Exchange 2. Build the board section by section following the spec in the reference file. Each section corresponds directly to one agenda item in the 60-minute kick-off session:

1. **Welcome & Introductions** — attendee list, session context
2. **Why We're Here** — customer outcomes and success statement
3. **Engagement Plan Overview** — phased workstream timeline pre-populated from the Engagement Plan
4. **Ways of Working** — cadence table and communication norms
5. **Stakeholder Alignment** — team cards for Miro and customer sides
6. **Open Questions & Next Steps** — empty capture zones for live session use

Pre-populate all static content from the Engagement Brain and Plan. Leave all **interactive zones** empty — these are for live customer input during the session.

After completing the board, confirm the board URL is saved in the manifest's LINKED DOCUMENTS section (it should already exist since it's a pre-created board, but verify).

---

### Phase 3c: Create the kick-off deck

Use the `pptx` skill to create a kick-off presentation titled `[Customer Name] — Kick-Off — [YYYY-MM-DD].pptx` and save it to the engagement's `00_Admin` folder.

Build the following slides, pre-populated with customer-specific content:

**Slide 1 — Title**
- Title: "[Customer Name] | Engagement Kick-Off"
- Subtitle: "[Date] | [Engagement Type]"
- IA name and Miro logo

**Slide 2 — Agenda**
- Six agenda items with time allocations:
  1. Welcome & Introductions (5 min)
  2. Why We're Here (10 min)
  3. Engagement Plan Overview (15 min)
  4. Ways of Working (10 min)
  5. Stakeholder Alignment (10 min)
  6. Open Questions & Next Steps (10 min)

**Slide 3 — Meet the Team**
- Two columns: Miro Team (IA, AE, CSM with roles) | Customer Team (attendees with titles)

**Slide 4 — Why We're Here**
- Header: The customer's primary goal stated plainly
- 3–4 bullet points of desired outcomes from the Engagement Brain (use the customer's language)
- One line on what success looks like at the end of this engagement

**Slide 5 — Engagement Plan Overview**
- Visual timeline or table showing workstreams by quarter
- Each workstream: name, one-line outcome, estimated hours
- Total hours and engagement duration at the bottom
- MOST: label as "What we'll build together" | TAM: label as "Your transformation roadmap"

**Slide 6 — Ways of Working**
- Cadence table:
  | Meeting | Frequency | Purpose | Owner |
  |---|---|---|---|
  | Working Session | Weekly/Bi-weekly | Delivery & progress | IA |
  | Status Update | Weekly | Progress summary | IA → Slack + Drive |
  | Stakeholder Check-in | Monthly | Alignment + escalation | IA + AE |
  | Quarterly Review | Quarterly | Health check + plan refresh | IA + CSM |
- Communication: primary channel (Slack dealroom), async norms
- Document home: engagement Drive folder URL

**Slide 7 — Stakeholder Alignment**
- Simple table: Name | Title | Role in Engagement | Primary Contact for...
- Pre-filled with known stakeholders from Engagement Brain
- Leave one blank row — signals there's space to add during the session

**Slide 8 — Next Steps**
- Three columns: Action | Owner | By When
- Pre-fill with 2–3 immediate actions the IA already knows (e.g., "Share access to Miro board", "Confirm [stakeholder] availability for WS1")
- Leave remaining rows blank for live capture during the session

**Slide 9 — Thank You / Questions**
- Simple closing slide with IA contact info and Miro logo

---

## Phase 4: Confirmation summary

Once all three outputs are ready, present one clean summary:

```
✅ Kick-off materials ready for [Customer Name] ([Engagement Type])
📅 Session: [Date and Time]

📄 Facilitation Guide: [link]
🟡 Miro Board: [provided URL — content now added]
📊 Kick-Off Deck: [link]

All files saved to 00_Admin in the engagement Drive folder.

Tips for the session:
• Keep the facilitation guide open on a second screen — it has timing cues and suggested questions for each section
• The Miro board interactive zones are intentionally empty — let the customer fill them live
• Slide 8 (Next Steps) is designed to be completed together in the room
```

Then ask: *"Is there anything you'd like to adjust in any of the materials before the session?"*

---

## Error handling

- **If Miro board URL is invalid or inaccessible:** Ask the IA to confirm the board URL is correct and that they have edit access. Do not attempt to create a new board without explicit IA confirmation.
- **If Miro MCP calls fail:** Note which sections failed. Create a structured text outline of the board content in a Google Doc as a fallback, clearly labeled so the IA can build the board manually using the spec.
- **If no pptx skill is available:** Create the deck content as a structured Google Doc with clearly labeled slide sections instead.
- **If Drive save fails for any output:** Save to the working directory and provide a direct link with instructions to move it manually.
