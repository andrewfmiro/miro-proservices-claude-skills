# Engagement Brain — {{customer_name}}

> This is the canonical memory layer for this engagement. Update it after every customer session. Never delete past decisions — mark them resolved or superseded. Keep it factual; no speculation or filler.

---

## Customer Overview

| Field | Value |
|---|---|
| Account Name | {{customer_name}} |
| Engagement Type | {{engagement_type}} |
| Current Phase | Kick-Off |
| Next Milestone | {{next_milestone or TBD}} |
| Start Date | {{start_date}} |
| Expected End Date | {{end_date}} |
| Miro Org Size | {{org_size}} employees |
| Miro Licenses | {{miro_licenses}} |

---

## Team

| Role | Name |
|---|---|
| Delivery Specialist(s) | {{delivery_specialists}} |
| Account Executive | {{ae}} |
| Customer Success Manager | {{csm}} |

---

## Customer Stakeholders

{{#each stakeholders}}
- **{{name}}** — {{title}} ({{role_in_engagement}})
{{/each}}

{{#if no_stakeholders}}
TBD — to be populated after kick-off.
{{/if}}

---

## Current Priorities

_What the customer most needs from this engagement right now._

TBD — to be populated after kick-off.

---

## Strategic Goals

_The longer-term outcomes this engagement is designed to move the needle on._

{{#if desired_outcomes}}
{{desired_outcomes}}
{{else}}
TBD
{{/if}}

---

## Engagement Scope

_What is explicitly in scope: boards, workstreams, teams, deliverables._

TBD — to be confirmed during kick-off.

---

## Current Miro Usage

{{#if miro_usage}}
{{miro_usage}}
{{else}}
TBD — to be assessed during discovery.
{{/if}}

---

## Design & Technical Decisions

_Locked choices made during this engagement, with rationale. Never delete — mark as RESOLVED if superseded._

_(none yet)_

---

## Risks & Blockers

_Active risks and blockers. Remove items only when fully resolved — add a resolution note instead._

_(none identified yet)_

---

## Open Questions

_Questions that need answers before the engagement can progress._

_(none yet)_

---

## Action Items

_Current open actions. Owner and due date required for every item._

| Action | Owner | Due Date | Status |
|---|---|---|---|
| | | | |

---

## Adoption Challenges

_Obstacles to Miro adoption observed or anticipated at this customer._

TBD — to be populated during delivery.

---

## Success Metrics

_How we and the customer will know this engagement was successful._

TBD — to be confirmed during kick-off.

---

## Timeline & Milestones

| Milestone | Target Date | Status |
|---|---|---|
| Engagement Start | {{start_date}} | Upcoming |
| Kick-Off | TBD | Upcoming |
| Mid-Point Check-In | TBD | Upcoming |
| Final Deliverable | TBD | Upcoming |
| Engagement Close | {{end_date}} | Upcoming |

---

## Organizational Dynamics

_Relevant context about internal politics, champions, skeptics, or team dynamics that affect delivery._

TBD — to be populated as engagement progresses.

---

## Product Feedback & Feature Requests

_Customer-specific product feedback and requests to route back to Miro Product._

_(none yet)_

---

_Last updated: {{current_date}} by {{updated_by}}_
