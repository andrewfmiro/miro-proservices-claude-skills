---
name: engagement-setup
description: "Sets up a new PS (Professional Services) customer engagement from scratch. Use this skill whenever an Innovation Architect is kicking off a new MOST, TAM, or One-Time Service engagement and needs to create the standardized Google Drive folder structure, initialize the Engagement Brain, create an admin brief, and configure the daily call summary and weekly status update scheduled tasks. Trigger when the user says things like 'set up a new engagement', 'start a new customer engagement', 'onboard a new engagement', 'kick off an engagement for [customer]', 'create the folder structure for [customer]', or 'I have a new MOST/TAM engagement'. This skill should also be used proactively whenever a new engagement is mentioned for the first time in a conversation."
---

# Engagement Setup Skill

This skill sets up everything an Innovation Architect (IA) needs to run a PS engagement: the Google Drive folder structure, the Engagement Brain (the living memory layer for the engagement), the Admin Brief, and the scheduled tasks that keep information flowing automatically throughout delivery.

Work through the phases in order. Phases 0 and 1 must complete before the rest can begin. Phases 2, 3, and 4 are each internally parallelised — batch all operations within a phase, then move on.

---

## Phase 0: Pre-load reference files (before asking anything)

Before asking the IA any questions, immediately read both reference files **in parallel**:

- `references/engagement-brain-template.md`
- `references/admin-brief-template.md`

Do this silently — do not tell the IA you are reading them. These files are needed in Phases 3 and 4 and must be in context before any document creation begins.

---

## Phase 1: Smart intake

### Step 1.1 — Ask for the customer name only

Ask exactly this, as plain text:

> "What's the customer or account name for this engagement?"

Wait for the answer. Store it as `intake.customer_name`.

### Step 1.2 — Auto-assign the IA

Do **not** ask who the IA is. The logged-in user running this skill **is** the IA. Read the current user's identity from session context (the `userEmail` context value) and store it as `intake.ia_name`. If session context is unavailable, use the user's display name from whatever identity is accessible.

### Step 1.3 — Query Gong and Snowflake for account signals

Using `intake.customer_name`, query Gong and Snowflake **in parallel** to surface any of the following fields. Record whatever is found; fields not found will be collected from the IA in Step 1.5.

Fields to extract from Gong/Snowflake:
- `intake.ae` — Account Executive name
- `intake.csm` — Customer Success Manager name
- `intake.org_size` — approximate employee count or size band
- `intake.license_tier` — Miro license seat count or band
- `intake.miro_maturity` — how the customer currently uses Miro
- `intake.stakeholders` — key customer contacts (name, title, role)

### Step 1.4 — Check Drive for an existing manifest

Search Google Drive for any file named `_engagement_manifest` where the parent folder name contains `intake.customer_name`.

- If a manifest is found: warn the IA immediately — "I found an existing engagement folder for [Customer Name]. Do you want to continue setting up a new one, or are you looking to update the existing engagement?" Wait for the IA's decision before proceeding.
- If no manifest is found: proceed silently.

### Step 1.5 — Collect remaining required fields

#### Structured choices — use AskUserQuestion tool

Use the `AskUserQuestion` tool for all fields that have a defined option set. You may batch up to 4 questions per call. Ask **only** the questions whose fields were not already sourced from Gong/Snowflake.

Call AskUserQuestion with the following questions (skip any already known):

1. **Engagement type** — always ask this; it cannot be sourced automatically.
   - Question: "What type of engagement is this?"
   - Options: `MOST`, `TAM`, `One-Time Service`, `Other (specify below)`

2. **Org size** — ask only if `intake.org_size` is not yet known.
   - Question: "Approximately how large is [Customer Name]'s organization?"
   - Options: `Under 500 employees`, `500–2,000`, `2,000–10,000`, `10,000+`

3. **Miro license tier** — ask only if `intake.license_tier` is not yet known.
   - Question: "How many Miro licenses does [Customer Name] have?"
   - Options: `Under 50 seats`, `50–200 seats`, `200–500 seats`, `500+ seats`

4. **Miro maturity** — ask only if `intake.miro_maturity` is not yet known.
   - Question: "How would you describe [Customer Name]'s current Miro maturity?"
   - Options: `Brand new (just purchased)`, `Early adopters (some teams using)`, `Growing usage (multiple teams)`, `Mature (org-wide)`

If all four fields are already known from Gong/Snowflake, skip this AskUserQuestion call entirely.

#### Plain-text questions — batch into at most two exchanges

Group remaining plain-text fields into two exchanges. Skip an exchange entirely if **all** of its fields were already sourced from Gong/Snowflake.

**Exchange A — Operational details**

Ask as a single message if any of these fields are still unknown:

> "A few more operational details — please fill in what you can:
> - **AE name** (if not already known)
> - **CSM name** (if not already known)
> - **Engagement start date**
> - **Expected end date**
> - **Slack dealroom channel name** (e.g. `#deal-acme-corp`)"

Wait for the IA's reply. Store answers in `intake.ae`, `intake.csm`, `intake.start_date`, `intake.end_date`, `intake.slack_channel`.

**Exchange B — Engagement context**

Ask as a single message if any of these fields are still unknown:

> "Almost there — tell me about the engagement goals:
> - **Desired customer outcomes** — what does success look like for [Customer Name]?
> - **Key stakeholders** (name, title, role) — add anyone I haven't already found (if none, say 'confirmed')
> - **Any additional Miro context** — how they're using it today, which teams, pain points (if none, say 'covered')"

Wait for the IA's reply. Store answers in `intake.outcomes`, `intake.stakeholders` (merge with any Gong findings), and `intake.miro_context`.

### Step 1.6 — Show pre-fill summary and proceed

After all fields are collected, display a compact summary to the IA:

```
Here's what I have — let me know if anything needs correcting before I set up the workspace:

Customer:        [intake.customer_name]
Engagement type: [intake.engagement_type]
IA:              [intake.ia_name]
AE / CSM:        [intake.ae] / [intake.csm]
Start → End:     [intake.start_date] → [intake.end_date]
Slack channel:   [intake.slack_channel]
Org size:        [intake.org_size]
License tier:    [intake.license_tier]
Miro maturity:   [intake.miro_maturity]
Stakeholders:    [list intake.stakeholders, one per line]
Outcomes:        [intake.outcomes]
```

Then say: "I'll start building the workspace now." Proceed immediately without waiting unless the IA replies with a correction. If a correction comes, update the relevant `intake` field and proceed.

---

## Phase 2: Create Drive folder structure

Create all 9 folders **simultaneously in a single parallel batch** — do not create them one at a time. Issue all `create_file` calls (with `mimeType: application/vnd.google-apps.folder`) at the same time and collect the resulting folder IDs.

**Top-level folder name format:** `[Customer Name] — [Engagement Type] — [YYYY-MM]`
where YYYY-MM is derived from `intake.start_date`.

Example: `Acme Corp — MOST — 2026-06`

| Variable | Folder title | Parent |
|---|---|---|
| `folder_root` | `[Customer Name] — [Engagement Type] — [YYYY-MM]` | My Drive root |
| `folder_admin` | `00_Admin` | `folder_root` |
| `folder_transcripts` | `01_Transcripts` | `folder_root` |
| `folder_recaps` | `02_Meeting_Recaps` | `folder_root` |
| `folder_deliverables` | `03_Deliverables` | `folder_root` |
| `folder_brain` | `04_Engagement_Brain` | `folder_root` |
| `folder_strategy` | `05_Strategy_Assets` | `folder_root` |
| `folder_status` | `06_Status_Updates` | `folder_root` |
| `folder_closeout` | `07_Closeout` | `folder_root` |

Note: `folder_root` must be created first (it is the parent for all others). The remaining 8 subfolders can all be created in parallel once `folder_root`'s ID is known.

After all folders exist, create the manifest document in `folder_root` titled `_engagement_manifest` (the leading underscore keeps it at the top of the folder listing). This is a plain-text Google Doc with the following content:

```
ENGAGEMENT MANIFEST
===================
Customer:        [intake.customer_name]
Engagement Type: [intake.engagement_type]
Start Date:      [intake.start_date]
End Date:        [intake.end_date]
IA:              [intake.ia_name]
AE:              [intake.ae]
CSM:             [intake.csm]
Slack Dealroom:  [intake.slack_channel]

FOLDER IDs
==========
Root:                [folder_root ID]
00_Admin:            [folder_admin ID]
01_Transcripts:      [folder_transcripts ID]
02_Meeting_Recaps:   [folder_recaps ID]
03_Deliverables:     [folder_deliverables ID]
04_Engagement_Brain: [folder_brain ID]
05_Strategy_Assets:  [folder_strategy ID]
06_Status_Updates:   [folder_status ID]
07_Closeout:         [folder_closeout ID]

LINKED DOCUMENTS
================
Engagement Brain: [populated in Phase 3]
Admin Brief:      [populated in Phase 3]
```

The manifest is the single lookup table all future skills use to find the right folder for this engagement.

---

## Phase 3: Create Engagement Brain and Admin Brief in parallel

Create both documents **simultaneously** — they do not depend on each other.

### Engagement Brain

Use the template loaded in Phase 0 from `references/engagement-brain-template.md`.

- Title: `Engagement Brain — [Customer Name]`
- Location: `folder_brain` (`04_Engagement_Brain`)
- Populate every section using `intake` data. Mark any field that was not provided as `TBD`.
- The goal is a complete first draft the IA can immediately use — not a blank template.

### Admin Brief

Use the template loaded in Phase 0 from `references/admin-brief-template.md`.

- Title: `Engagement Brief — [Customer Name]`
- Location: `folder_admin` (`00_Admin`)
- Populate from `intake` data. This is a concise reference covering team, timeline, and customer context at a glance.

After both documents are created, update the manifest's `LINKED DOCUMENTS` section with both doc links in a **single write** (not two separate updates).

---

## Phase 4: Create scheduled tasks in parallel

Create both scheduled tasks **simultaneously**.

### Task 1: Daily call summary

**Purpose:** Each day, pull Gong calls from the previous 24 hours for this customer, save transcripts to Drive, and generate structured recaps.

**Schedule:** Daily at 7:00 AM (IA's local timezone if known, otherwise UTC).

**Task prompt:**

```
You are running the daily call summary for the [intake.customer_name] engagement.

Using the Snowflake connector, query for any Gong call transcripts or summaries from the last 24 hours where the account name contains "[intake.customer_name]".

If calls are found:
1. For each call, create a dated Google Doc in folder ID [folder_transcripts ID] titled:
   YYYY-MM-DD_[CustomerName]_[Topic]
   (Derive the topic from the call content.)
2. Save the full transcript or summary content to that doc.
3. Create a second Google Doc in folder ID [folder_recaps ID] with the same date-based title, containing:
   - Date and participants
   - Key discussion points (3–5 bullets)
   - Decisions made
   - Action items with owners and due dates
   - Open questions surfaced

If no calls are found for the last 24 hours, do nothing.
```

### Task 2: Weekly status update

**Purpose:** Each week, synthesize recent activity into a status update and post it to Drive and Slack.

**Schedule:** Every Monday at 8:00 AM (IA's local timezone if known, otherwise UTC).

**Task prompt:**

```
You are generating the weekly status update for the [intake.customer_name] engagement ([intake.engagement_type]).

1. Read the Engagement Brain from [Engagement Brain doc ID].
2. Read all files created in the last 7 days in folder ID [folder_recaps ID] (meeting recaps).
3. Read all files created in the last 7 days in folder ID [folder_deliverables ID] (deliverables).

Based on this context, write a weekly status update with the following structure:

## [Customer Name] — Weekly Status Update — [Date]

**Engagement:** [Type] | **IA:** [intake.ia_name] | **Phase:** [current phase]

### This Week
- What was accomplished

### Next Week
- What is planned

### Action Items
- [ ] Item | Owner | Due date

### Risks & Blockers
- Any active risks or blockers (or "None" if clear)

### Engagement Health
One sentence overall health statement.

Save the status update as a Google Doc in folder ID [folder_status ID] titled:
YYYY-MM-DD_[CustomerName]_WeeklyStatus

Then post the full status update content as a message to Slack channel [intake.slack_channel].
```

---

## Phase 5: Confirmation summary

Once all phases are complete, output a single clean confirmation. Do not produce interim check-ins during setup.

```
Engagement setup complete for [Customer Name] — [Engagement Type]

Drive Folder:     [link to folder_root]
Engagement Brain: [link to Engagement Brain doc]
Admin Brief:      [link to Admin Brief doc]

Subfolders created:
  00_Admin            — SOW, contracts, kickoff prep
  01_Transcripts      — Raw call transcripts (populated by daily task)
  02_Meeting_Recaps   — AI-generated summaries (populated by daily task)
  03_Deliverables     — Customer-facing outputs
  04_Engagement_Brain — Living engagement memory
  05_Strategy_Assets  — Workshop guides, session materials
  06_Status_Updates   — Weekly reports (populated by weekly task + Slack)
  07_Closeout         — Exec Summary, Retro, Customer Story

Scheduled tasks configured:
  Daily call summary   — runs daily at 7:00 AM
  Weekly status update — runs Mondays at 8:00 AM, posts to [intake.slack_channel]

The Engagement Brain has been pre-populated with everything gathered. Update it after your first session with the customer.
```

---

## Error handling

**If a Drive folder creation fails:** Note the error, skip that folder, and list it in the Phase 5 confirmation as "needs manual creation" with the folder name. Do not abort the entire setup.

**If the Engagement Brain or Admin Brief creation fails:** Note the error in the confirmation. Provide the template content inline so the IA can create the doc manually.

**If a scheduled task fails to configure:** Note it in the confirmation and paste the full task prompt from Phase 4 so the IA can configure it manually via the scheduled tasks tool.

**If Gong/Snowflake queries return no results:** Proceed without those fields — they will be collected from the IA in the plain-text exchanges. Do not mention the failed queries to the IA unless they ask.

**If the IA has no Slack channel yet:** Omit the Slack posting step from the weekly status task prompt and note in the confirmation: "Slack posting not configured — update the weekly task once the dealroom channel is created."

**If an existing manifest is found (Step 1.4) and the IA chooses to proceed anyway:** Append a version suffix to the new root folder name, e.g. `Acme Corp — MOST — 2026-06 (v2)`, so the existing engagement is not overwritten.
