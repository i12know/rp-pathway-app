# RP Pathway App â€” Part 1: Product Requirements

*Figure 1 â€“ RP Discipleship Pathways Map*

Redemption Point church (RP) envisions discipleship as a journey that starts with entry into faith and ends with multiplying disciple-makers. We dream of an app that people can click through or tap on, and at each point, they get a little explanation of what that pathway is about, sign up right there, or even volunteer to mentor others on the pathway they have been through already. This would help our church to be more organized in the organic disciplemaking process.

**This document contains four parts:**

1. **Product Requirements** for the RP Disciplemaking Pathway App (web-first, phone-friendly).
2. System Architecture and technical integration strategy.
3. Technical Integration with ChMeetings for RP Membership.
4. A Hybrid Backend Integration with both ChMeetings and Disciple.Tools Proposal.

> **Versioning:** This document was revised on 12/25/2025 based on Draft 5 of the RP Discipleship Roadmap.

---

## 1. Problem Statement

Today, next steps are real but hard to discover and coordinate:

- Visitors and newer believers don't know what the next step is or what it requires.
- Signups happen in scattered ways (word-of-mouth, texts, hallway conversations), making follow-up inconsistent.
- Leaders can't easily see bottlenecks (too many signups for one Track, too few Companions, slow follow-up).
- Mature members want to help but don't see clear on-ramps to mentor.

We need a single experience that clarifies meaning, expectations, and action for each step while preserving the organic, relational nature of discipleship.

---

## 2. Vision

Create a single, visual, interactive "pathway map" that helps people:

- Understand where they are spiritually and what the next step could be.
- Learn what each waypoint means (clear explanation, expectations, resources).
- Sign up for the next step.
- Track progress and invite others to walk with them.

---

## 3. Goals and Non-Goals

### Goals

1. Make the Pathway understandable in 60 seconds for a newcomer.
2. Make it easy to take one concrete next step (signup) in under 2 minutes.
3. Reduce time-to-first-human-contact after signup.
4. Give members a simple way to track progress and see recommended next steps.
5. Increase Companion supply and improve coverage per Track.
6. Provide administrators actionable visibility into signups, starts, completions, and bottlenecks.

### Non-Goals (initially)

- Building a full learning management system (LMS).
- Replacing existing church systems of record.
- Fully automated matching without human oversight.
- In-app real-time chat.

---

## 4. Primary Users and Roles

| Role | Description |
|------|-------------|
| **Guest / Visitor** | Exploring, not logged in. |
| **Member** | Logged in, can sign up, track progress. |
| **Companion / Disciplemaker** | A member qualified by a leader to walk with others through a waypoint. |
| **Pathway Admin** | Staff or leaders who manage content, cohorts, signups, and reporting. |

---

## 5. Core Concepts (Product Vocabulary)

| Term | Definition |
|------|------------|
| **Pathway Map** | The visual landscape with clickable waypoints. |
| **Waypoint** | A meaningful step (e.g., "Meeting Jesus", "Starting Foundations", "Baptism"). |
| **Pathway Track** | A guided sequence within a waypoint (e.g., "Gospel of John" within "Meeting Jesus"). |
| **Stable ID** | A permanent identifier used for mapping across systems even if display names change (e.g., `waypoint_id = meeting-jesus`, `track_id = life-issues`). |
| **Pathway Trail** | A Pathway Track designed for one-on-one or one-on-two guided meetings. |
| **Milestone Waypoint** | A waypoint tracked via profile flag rather than cohort enrollment (e.g., baptism, membership renewal). |
| **Resource** | A link, PDF, video, worksheet, or sermon clip attached to a waypoint. |
| **Cohort** | A scheduled run of a Pathway Track (dates, leader, location, capacity). |
| **Signup** | A person registering interest in a waypoint or cohort. |
| **Progress** | The member's self-reported status on a waypoint (not started, in progress, completed). |
| **Companion Offer** | A member volunteers to walk with someone through a track; requires verified completion for that track (not just self-reported). |
| **Completion confidence** | How completion was recorded: self-attested, leader-verified, or imported/historical. Verified is required for companions and hard-gated leadership steps. |
| **Match** | An assignment between a signup (learner) and a Companion. |
| **My Pathway** | A member's self-reported progress across key Waypoints (stored as 8 Waypoint checkboxes). |
| **Huddle** | Micro-group of two to five people walking through a track together. |

---

## 6. Experience Principles

1. **Clarity over completeness:** Short explanations, obvious calls-to-action.
2. **Human-first:** The app accelerates relationships; it doesn't replace shepherding.
3. **One next step:** Always show the most recommended next action.
4. **Low friction:** Guest-friendly signup without requiring an account.
5. **Trustworthy:** Privacy-aware, transparent about how info will be used.
6. **Bilingual by design:** English + Vietnamese as baseline.

---

## 7. Success Metrics

Review monthly. Favor metrics that trigger action.

| Metric | Definition |
|--------|------------|
| **Active Next Step Rate** | % of active people with a next step currently in progress. |
| **Signup to Start Rate** | % of signups that turn into actual participation. |
| **Start to Complete Rate** | % of starters who finish the track. |
| **Disciplemaker Coverage** | Per track, ratio of active learners to available companions. |
| **Time to First Contact** | Median days from signup to first human follow-up. Monitor backlog >7 days. |

### Operational SLA: Submission Triage

| Requirement | Target |
|-------------|--------|
| **Triage Owner** | Designated staff member (or rotating schedule) |
| **Check Frequency** | Daily (weekdays minimum) |
| **Assign Owner** | Within 24 hours of submission |
| **First Contact** | Within 48 hours of submission |
| **Escalation** | Submissions >7 days without contact flagged to Pathway Admin |

This is an operational commitment, not a software feature. Document the triage owner in ChMeetings or church ops documentation.

---

## 8. Scope and Feature Set

### MVP (Phase 1)

- Interactive map view (tap/click on a waypoint).
- List view as accessible alternative.
- Waypoint detail panel: name, purpose, expectations, prerequisites, time commitment, resources, next steps.
- Prerequisite policy:
  - Recommended prerequisites (default): shown as guidance; do not block sign-up.
  - Hard-gated prerequisites (rare): CTA is replaced with â€œStart here firstâ€ (or â€œRequest admin helpâ€) until prerequisite is met or admin overrides.
  - Hard-gates are limited to: (a) Companion eligibility, (b) leadership-facing tracks, (c) any safety/policy requirement.
- Primary CTA: "Sign up" for cohort or express interest.
- Simple signup flow (guest-friendly): name, phone, email, preferred language, notes.
- Track selection (or "help me choose").
- Option to indicate "I am familiar with this and can help."
- Admin export (CSV) of signups with status.

### Phase 2: Member Progress

- Login support (member authentication).
- Self-reported progress tracking: mark tracks as started or completed.
- Optional personal notes.
- Personalized "My Next Steps" recommendation.

### Phase 3: Companions

- Companion eligibility: Leaders qualify members who have completed a track.
- Companion availability toggle and preferences (time, language, gender).
- Leader-assigned matching (no automated matching).
- Email notifications for new matches.

### Phase 4: Measurement and Scaling

- Admin dashboards (signups, completion rates, bottlenecks).
- Integration with church management and discipleship tracking systems.
- Multi-language content workflow (English and Vietnamese).

---

## 9. User Journeys

### A. Guest Explores and Signs Up

1. Opens pathway page from website.
2. Taps waypoint on map.
3. Reads the explanation.
4. Taps "Sign up."
5. Chooses a Track/Cohort (or "help me decide").
6. Submits form.
7. Sees confirmation + recommended next step while waiting.

### B. Member Tracks Progress

1. Logs in.
2. Map shows progress markers.
3. Taps waypoint.
4. Marks "Started" or "Completed."
5. Next recommended waypoint becomes highlighted.

### C. Member Becomes a Companion

1. Member completes a waypoint.
2. Leader qualifies member as eligible to mentor others for that track.
3. Member toggles "I am available to walk with someone."
4. Member adds availability details.
5. Leader assigns seekers to this companion.

### D. Admin Manages Follow-Up

1. Views signup inbox sorted by age (how long waiting).
2. Assigns follow-up owner to each signup.
3. Matches learner with Companion or enrolls into Cohort.
4. Monitors bottlenecks and coverage gaps via reports.

---

## 10. UX and UI Specifications

### Layout

- Responsive web app with two optimized layouts:
  - **Portrait (phone):** Square map with detail panel below.
  - **Landscape / desktop:** Square map with side panel.
- List view available as accessible alternative.

### Map Interaction

- Pan and zoom (touch gestures on phone).
- Tappable hotspots (waypoint markers).
- Visual states: Default, Hover, Selected, Completed, Recommended next.
- Target: interactive in under 2 seconds on average connections.

### Waypoint Detail Panel

- Title + short description.
- "What this is" and "What to expect."
- Expected commitment: time, duration, meeting style.
- Prerequisites (if any).
- Track options (recommended + alternatives).
- Resources.
- Primary CTA: Sign up or express interest for all available pathway tracks.
- Secondary actions: Mark progress (members), Offer to help (qualified members).

### Accessibility

- Keyboard navigable for desktop.
- Sufficient contrast and readable type.
- Screen-reader labels for markers.
- List view for non-visual browsing.

---

## 11. Content Model

### Waypoint Fields

| Field | Description |
|-------|-------------|
| ID | Stable slug |
| Name | Display name |
| Short summary | 1â€“2 sentences |
| Full explanation | Detailed description |
| Why it matters | Motivation |
| What to expect | Time, format, outcomes |
| Prerequisites | Required prior waypoints (if any) |
| Prerequisite mode | recommended (default) or hard-gated (rare) |
| Estimated commitment | Duration |
| Waypoint type | Cohort-based or milestone |
| Tracks | One-to-many |
| Resources | Links + attachments |
| Next steps | Links to other waypoints |
| Languages supported | en, vi |

### Track Fields

| Field | Description |
|-------|-------------|
| ID | Stable slug |
| Name | Display name |
| Short description | What this track covers |
| Format | Self-paced, group, Trail/1:1, Huddle |
| Typical duration | Weeks/sessions |
| Prerequisites | Recommended prior tracks by default; a small subset are hard-gated (see Prerequisite policy) |
| Resources | Links + attachments |
| Cohorts | Zero-to-many |

Rule: track_id is canonical; ChMeetings Group Name and â€œCurriculum Completedâ€ option label must map 1:1 to track_id (labels may change, IDs must not).

### Cohort Fields

| Field | Description |
|-------|-------------|
| ID | Stable slug |
| Track | Parent track reference |
| Start/end dates | Schedule |
| Meeting cadence | Weekly, etc. |
| Location | Physical address or online link |
| Language | en or vi |
| Capacity | Max participants |
| Leaders | Assigned leader(s) |

### Content Governance

- Only a small group can edit pathway content.
- Versioning discipline: Draft â†’ Review â†’ Publish.
- Content should aim for clarity and action, not long essays.

---

## 12. Data and Privacy

- Collect only what is necessary for follow-up.
- Minimum for signups: name + one reliable contact method.
- Clearly disclose why data is collected and how it will be used.
- Sensitive notes should be optional and protected.
- Member progress data visible only to the member and authorized staff.
- Provide a basic "request deletion" contact path.

---

## 13. Rollout Plan

| Phase | Scope |
|-------|-------|
| **Phase 1 (MVP)** | Clickable map + list view + waypoint detail + signup + admin export |
| **Phase 2** | Member login + self-reported progress tracking |
| **Phase 3** | Companion qualification + leader-assigned matching + notifications |
| **Phase 4** | Admin dashboards + integrations + multi-language workflow |

---

## 14. Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Feature creep (turning into an LMS) | Keep MVP focused on clarity + signup + follow-up |
| Low follow-up capacity | Prioritize admin inbox + time-to-first-contact + companion supply metrics |
| Bilingual content drift | Clear content governance and translation workflow |
| Privacy/safety for minors | Minimal collection, guardian fields, admin review queue |
| Companion matching safety | Leader-assigned only; no automated matching |

---

## 15. Product Decisions

| Decision | Rationale |
|----------|-----------|
| No login required for public map and signup | Lower friction for guests |
| Self-reported progress allowed | Leader verification only needed for Companion eligibility |
| Leader-assigned companion matching | Simpler than automated matching; allows human judgment |
| Launch languages: English and Vietnamese | Primary congregation languages |
| Cohort-based model for curriculum tracks | Matches current operational model |
| Only Pathway Admin sees seeker waiting list | Companions just need availability status; admin handles assignment |
| Disciplemaker Coverage surfaced via Success Metrics report | Admin generates report to identify gaps |
| Progress is stored in ChMeetings as (1) My Pathway (8 waypoint checkboxes), (2) Curriculum Completed, and (3) Verified to Lead (staff-only); Baptism/Membership remain separate date fields | Avoids per-waypoint flags and keeps IDs consistent across the stack |

---

## 16. Edge Cases

| Scenario | Handling |
|----------|----------|
| Guest submits duplicate signup | Dedupe by email; surface to admin |
| Cohort reaches capacity | **MVP:** Admin manually updates Track status to "Closed" or "Waitlist" (via text label change). Users are routed to a generic waitlist form. **Future:** Automated capacity check. |
| Cohort canceled | Notify enrolled users; offer alternatives |
| Companion becomes unavailable | Can toggle off without losing history |
| No Companion available for track | Admin marks "needs leader"; suggest alternate tracks or next cohort |
| Learner becomes unresponsive | Admin can close request with reason |
| Track renamed | Reporting maintains continuity via stable IDs |
| Minor signs up | Guardian fields required; admin review queue |
