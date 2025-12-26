# RP Pathway App â€” Part 2: System Architecture

> **Revision:** December 2025 â€” ChMeetings-first approach + Builder-generated frontend  
> **Status:** Draft for review

---

## 1. Architecture Principles

1. **ChMeetings is the system of record** for people, signups, group rosters, and progress tracking.
2. **WordPress is the presentation layer** â€” map UI, waypoint content, and links to ChMeetings.
3. **No duplicate data stores** â€” the plugin does not maintain signups or progress tables.
4. **Guest-friendly** â€” no WordPress login required; public ChMeetings forms handle intake.
5. **Minimal custom code** â€” leverage ChMeetings native features (forms, bulk actions, custom fields) before building middleware.
6. **Generated frontend** â€” use https://github.com/i12know/wp-img-map-plugin-builder (an AI Studio tool built to generates WordPress plugin code for image maps, specifically noted as "for RP Pathway prototype") to generate map UI from JSON data; hand-code only what the Builder cannot produce.

---

## 2. System Context

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                        VISITOR / MEMBER                         â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                              â”‚
                              â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                  RP WEBSITE (WordPress + Divi)                  â”‚
â”‚  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”  â”‚
â”‚  â”‚              RP Pathway Plugin (Presentation)             â”‚  â”‚
â”‚  â”‚  â€¢ Generated shortcode renders map + hotspots             â”‚  â”‚
â”‚  â”‚  â€¢ Waypoint content from JSON data file                   â”‚  â”‚
â”‚  â”‚  â€¢ Detail panel with CTA buttons                          â”‚  â”‚
â”‚  â”‚  â€¢ Links/embeds to ChMeetings forms                       â”‚  â”‚
â”‚  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                              â”‚
                              â”‚ Links / Embeds
                              â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                   CHMEETINGS (System of Record)                 â”‚
â”‚  â€¢ People profiles + custom fields (My Pathway, Curriculum)    â”‚
â”‚  â€¢ Forms (public intake)                                        â”‚
â”‚  â€¢ Groups (curriculum rosters)                                  â”‚
â”‚  â€¢ Events (cohort scheduling)                                   â”‚
â”‚  â€¢ Follow-ups (staff workflow)                                  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                              â”‚
                              â”‚ Phase 4 (Future)
                              â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                 DISCIPLE.TOOLS (Future - Phase 4)               â”‚
â”‚  â€¢ Distributed disciplemaker tracking                           â”‚
â”‚  â€¢ Missional community coordination                             â”‚
â”‚  â€¢ Advanced reporting                                           â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

---

## 3. WordPress Plugin Scope

### 3.1 What the Plugin Does

| Function | Description |
|----------|-------------|
| **Map rendering** | Display interactive pathway map via shortcode (generated) |
| **Hotspot interaction** | Click/tap waypoints to view details (generated) |
| **Waypoint content** | Descriptions, resources, prerequisites from JSON data file |
| **CTA routing** | Link buttons to ChMeetings forms/events |
| **Responsive layout** | Desktop side panel, mobile stacked layout (generated) |
| **Accessibility** | Keyboard navigation, screen reader labels (generated) |
| **Bilingual content** | English/Vietnamese field variants (Phase 2) |

### 3.2 What the Plugin Does NOT Do

| Function | Handled By |
|----------|------------|
| Signup form submission | ChMeetings Forms |
| People records | ChMeetings People |
| Progress tracking | ChMeetings custom fields |
| Group enrollment | ChMeetings Groups (manual/bulk) |
| Follow-up workflow | ChMeetings Follow-ups |
| User authentication | Not required for MVP |

---

## 4. Data Model

### 4.1 Canonical Data Source: `rp-pathway-waypoints.json`

For MVP, waypoint content is stored in a JSON file rather than a WordPress CPT. This file is consumed by the Builder to generate the plugin.

**Location:** Project repository root or `/data/rp-pathway-waypoints.json`

**Schema:** See `rp-pathway-waypoints-README.md` for full documentation.

**Key structures:**

```json
{
  "waypoints": [
    {
      "waypoint_id": "meeting-jesus",
      "display_name": "Meeting Jesus",
      "summary": "...",
      "full_description": "...",
      "prerequisites_recommended": [],
      "prerequisites_hard": [],
      "next_steps": ["starting-foundations"],
      "hotspots": [
        { "label": "Gospel of John", "position": { "x": 28.9, "y": 9.5, "width": 8.8, "height": 5.0 } }
      ],
      "tracks": [
        { "track_id": "life-issues", "name": "Gospel of John (Life Issues)", "format": "Trail (1:1)", "duration": "7-12 sessions", "cta_url": "", "is_primary": true }
      ]
    }
  ]
}
```

**Definition:** `waypoint_id` and `track_id` are the canonical key used across WordPress, ChMeetings mappings, and Disciple.Tools later.

### 4.2 Future: Custom Post Type (Phase 2+)

If content changes frequently or non-developers need to edit, migrate to `rp_waypoint` CPT:

**Post fields:**
- `post_title` â€” Waypoint name
- `post_content` â€” Full explanation
- `post_name` â€” Stable slug/ID (= waypoint_id)

**Post meta fields:**

| Meta Key | Type | Description |
|----------|------|-------------|
| `_rp_short_summary` | string | 1-2 sentence description |
| `_rp_why_it_matters` | string | Motivation text |
| `_rp_what_to_expect` | string | Time, format, outcomes |
| `_rp_time_commitment` | string | Duration |
| `_rp_prerequisites_recommended` | array | Waypoint IDs (non-blocking) |
| `_rp_prerequisites_hard` | array | Waypoint IDs (blocking) |
| `_rp_next_steps` | array | Recommended next waypoints |
| `_rp_resources` | array | Links/attachments |
| `_rp_tracks` | array | Track definitions |
| `_rp_chmeetings_form_url` | string | Primary CTA form URL |
| `_rp_map_position` | object | {x, y, width, height} percentages |

**Bilingual fields (Phase 2):**
- `_rp_short_summary_vi`
- `_rp_why_it_matters_vi`
- `_rp_what_to_expect_vi`
- `_rp_full_explanation_vi`

### 4.3 Taxonomies (Phase 2+)

| Taxonomy | Purpose | Terms |
|----------|---------|-------|
| `rp_stage` | Discipleship direction | `upward`, `inward`, `outward` (matches map regions and 3 rhythms) |
| `rp_category` | Content category | gospel, community, mission, leadership |
| `rp_language` | Content language | en, vi |

Note: Waypoint-level grouping is handled by the `rp_waypoint` CPT itself; no separate taxonomy needed.

### 4.4 No Custom Tables Required

ChMeetings handles all user data. No `wp_rp_signups`, `wp_rp_progress`, or similar tables.

---

## 5. Plugin Architecture

### 5.1 Generation Workflow

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                    CONTENT WORKFLOW                             â”‚
â”‚                                                                 â”‚
â”‚  rp-pathway-waypoints.json                                      â”‚
â”‚         â”‚                                                       â”‚
â”‚         â–¼                                                       â”‚
â”‚  wp-img-map-plugin-builder (GitHub tool)                        â”‚
â”‚         â”‚                                                       â”‚
â”‚         â–¼                                                       â”‚
â”‚  wp-image-map-rp-pathway/ (generated plugin)                    â”‚
â”‚         â”‚                                                       â”‚
â”‚         â–¼                                                       â”‚
â”‚  Install in WordPress                                           â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

**To update content:**
1. Edit `rp-pathway-waypoints.json`
2. Re-run Builder
3. Replace plugin in WordPress

### 5.2 Generated Plugin Structure

```
wp-image-map-rp-pathway/
â”œâ”€â”€ wp-image-map-rp-pathway.php    # Main plugin file (generated)
â”œâ”€â”€ assets/
â”‚   â””â”€â”€ map-image.png              # Pathway map (1080x1080)
â””â”€â”€ readme.txt                     # Plugin metadata
```

The generated plugin contains:
- Shortcode registration `[wp-map-rp-pathway]`
- Inline CSS for responsive layout and hotspot styling
- Inline JS for panel interaction (hover, click, keyboard)
- All waypoint data embedded as HTML data attributes

### 5.3 Shortcode Usage

```php
// Basic usage (embed on any page)
[wp-map-rp-pathway]
```

Future shortcode parameters (requires Builder enhancement):
- `lang="vi"` â€” Vietnamese content
- `stage="meeting-jesus"` â€” Filter to single waypoint

### 5.4 REST API Endpoints (Deferred)

REST endpoints are not needed for MVP since all data is embedded in the generated plugin. 

If needed later for dynamic content:

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/rp-pathway/v1/waypoints` | GET | Public | List all waypoints |
| `/rp-pathway/v1/waypoints/{slug}` | GET | Public | Single waypoint detail |

---

## 6. ChMeetings Integration

### 6.1 Custom Profile Fields

Create these in ChMeetings Admin > Settings > Custom Fields.

**IMPORTANT: ID Prefix Convention**

All ChMeetings labels must include the canonical `track_id` as a prefix to prevent naming drift. Format: `{track_id}: {Human-Readable Label}`

This ensures stable IDs even if someone edits the human-readable portion later.

**Field: My Pathway** (Checkbox - 8 options; multi-select)
```
- meeting-jesus: Read through Jesus' Life
- starting-foundations: Understand Faith Foundations
- baptism-membership: Commit to Jesus + a Church
- spiritual-rhythms: Establish Spiritual Rhythms
- gospel-in-life: Live the Gospel in Life
- disciplemaking: Become a Disciplemaker
- ministry-skills: Develop Ministry Skills
- multiply-community: Multiply Gospel Community
```
Interpretation: checked = Waypoint milestone completed (self-reported or admin). "In progress" is inferred from Curriculum Group membership / cohort enrollment.

**Field: Curriculum Completed** (Checkbox - multiple select)
```
- life-issues: Gospel of John (Life Issues)
- brown-booklet: The Life and Teaching of Jesus
- jfs: Just for Starters
- eight-habits: 8 Habits for Growth
- exp-god: Experiencing God
- pdl: Purpose Driven Life
- rooted: Rooted
- rpms-groups: RPMs-TEAMS Growth-Groups
- gospel-in-life: Gospel in Life
- dm-journey: 40-Day Disciple-Making Journey
- dm-workshop: 4 Chairs Discipleship
- strategy: SonLife Strategy
- foundation: Foundation of Ministry
- foundation-cohort: Coaching Cohort on Foundation of Ministry
[Add others as needed with track_id prefix]
```

**Field: Verified to Lead** (Checkbox - multiple select; office staff only)
- Option labels match Curriculum Completed exactly (including ID prefix)
- Meaning: leader-verified completion (eligible to mentor/lead others through that track)

### 6.2 Curriculum Groups

Create one ChMeetings Group per curriculum track. Use ID prefix in group names.

| Group Name | Waypoint | Notes |
|------------|----------|-------|
| life-issues: Gospel of John (Life Issues) | Meeting Jesus | Disable Group Chat |
| brown-booklet: The Life and Teaching of Jesus | Meeting Jesus | Disable Group Chat |
| jfs: Just for Starters | Starting Foundations | Disable Group Chat |
| eight-habits: 8 Habits for Growth | Establishing Rhythms | Disable Group Chat |
| exp-god: Experiencing God | Establishing Rhythms | Disable Group Chat |
| pdl: Purpose Driven Life | Establishing Rhythms | Disable Group Chat |
| rooted: Rooted | Establishing Rhythms | Disable Group Chat |
| rpms-groups: RPMs-TEAMS Growth-Groups | Establishing Rhythms | Disable Group Chat |
| gospel-in-life: Gospel in Life | Living the Gospel | Disable Group Chat |
| dm-journey: 40-Day Disciple-Making Journey | Changing Lives | Disable Group Chat |
| dm-workshop: 4 Chairs Discipleship | Changing Lives | Disable Group Chat |
| strategy: SonLife Strategy | Advancing God's Movement | Disable Group Chat |
| foundation: Foundation of Ministry | Advancing God's Movement | Disable Group Chat |
| foundation-cohort: Coaching Cohort on Foundation of Ministry | Advancing God's Movement | Disable Group Chat |

**Group Leader = Disciplemaker** (operational convention)

### 6.3 Public Intake Forms

Create ChMeetings Forms for each CTA:

**Form: Join a Curriculum Group**
- Fields: Name, Email, Phone, Preferred Language
- Curriculum Group (dropdown matching group names)
- Status: "Want to go through it" / "Completed and can help others"
- Conditional: If can help others â†’ "Who helped you?" (optional)
- Store/submit the hidden field of track_id alongside the selected curriculum (even if the display label changes later).

**Form: Request for Materials to Mentor**
- Mentor Fields: Name, Email, Phone
- Mentee Text Area: ask for Name(s)
- Pathway Track Interest (dropdown)
- Number of materials
- Preferred meeting times

**Form: Express Interest** (generic)
- Fields: Name, Email, Phone
- Waypoint (dropdown)
- Notes

### 6.4 Intake Workflow (Manual)

```
1. Form submission arrives in ChMeetings > Forms > Submissions
2. Admin links submission to existing profile OR creates new profile
3. Admin updates "My Pathway" custom field (use automations if available)
4. Admin adds person to appropriate Curriculum Group
5. If person requests to help/mentor, Admin marks "Verified to Lead" for that track (after verification).
6. If Mentor is available â†’ Admin assigns Mentor as Group Leader
7. If materials requested â†’ Admin fulfills request
8. Admin creates Follow-up task for shepherd/staff with Group Mentor
```

No API automation required for MVP.

---

## 7. Map UI Specification

### 7.1 Approach: Generated Plugin

The map UI is generated by `wp-img-map-plugin-builder` from `rp-pathway-waypoints.json`. This eliminates hand-coded frontend work.

**Builder repository:** https://github.com/i12know/wp-img-map-plugin-builder

### 7.2 Map Image Specification

| Property | Value |
|----------|-------|
| Dimensions | 1080 Ã— 1080 px (1:1 aspect ratio) |
| Format | PNG with transparency support |
| File size | < 500KB (optimize with TinyPNG) |
| Responsive | CSS `width: 100%; height: auto;` |

### 7.3 Hotspot Data Structure

Defined in `rp-pathway-waypoints.json`, position values are percentages:

```json
{
  "label": "Gospel of John",
  "position": { "x": 28.9, "y": 9.5, "width": 8.8, "height": 5.0 }
}
```

Generated as:
```html
<a class="wp-map-rp-pathway-hotspot" 
   style="left: 28.9%; top: 9.5%; width: 8.8%; height: 5.0%;"
   data-waypoint-id="meeting-jesus"
   data-title="Meeting Jesus"
   data-desc="..."
   data-tracks='[...]'>
  <span class="wp-map-rp-pathway-sr-only">Meeting Jesus</span>
</a>
```

### 7.4 Detail Panel Behavior

| Trigger | Action |
|---------|--------|
| Hover (desktop) | Show waypoint in side panel |
| Click/tap | Show waypoint + persist selection |
| Keyboard focus | Same as hover |
| CTA click | Open ChMeetings form (new tab or modal) |

### 7.5 Responsive Layout

```
Desktop (>768px):
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                  â”‚   Detail    â”‚
â”‚      Map         â”‚   Panel     â”‚
â”‚                  â”‚             â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

Mobile (â‰¤768px):
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚      Map         â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚   Detail Panel   â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 7.6 Data Embedding Strategy

**Current state (Builder v1):** Waypoint data embedded in HTML data attributes.

**Target state (Builder v2):** Single JSON blob in page.

```html
<script>
var rpPathwayData = {
  "waypoints": [
    {
      "waypoint_id": "meeting-jesus",
      "title": "Meeting Jesus",
      "for": "The spiritually curious",
      "description": "We begin with the question...",
      "tracks": [...]
    }
  ]
};
</script>
```

**Why JSON blob is preferred:**
- Quote escaping / attribute injection risk with punctuation and bilingual content
- WordPress security guidance: escape output appropriately for attributes
- Larger text content is harder to maintain in attributes
- Bilingual expansion (Phase 2) becomes much safer

**Bridge mitigation (until Builder updated):**
- Use `wp_json_encode()` for UTF-8 safety
- Attribute-escape every string landing in HTML attributes
- Use `textContent` (not `innerHTML`) when rendering panel content
- Test with Vietnamese characters and special punctuation

---

## 8. Admin Interface (Deferred)

For MVP, content is managed via JSON file. Admin UI deferred to Phase 2.

### 8.1 Future: Menu Structure

```
RP Pathway (top-level menu)
â”œâ”€â”€ Dashboard        # Quick stats, getting started
â”œâ”€â”€ All Waypoints    # CPT list
â”œâ”€â”€ Add New Waypoint # CPT editor
â”œâ”€â”€ Stages           # Taxonomy manager
â”œâ”€â”€ Categories       # Taxonomy manager
â””â”€â”€ Settings         # Plugin configuration
```

### 8.2 Future: Waypoint Editor

Meta boxes for:
- Waypoint Details (summary, expectations, commitment)
- Map Position (coordinates)
- Connections (prerequisites, next steps)
- ChMeetings Integration (form URLs)

### 8.3 Future: Settings Page

| Setting | Type | Default |
|---------|------|---------|
| Default language | select | en |
| Map image URL | media picker | plugin default |
| ChMeetings base URL | url | (church's ChMeetings URL) |
| Enable bilingual | checkbox | false |

---

## 9. Security Considerations

### 9.1 Generated Plugin

| Concern | Mitigation |
|---------|------------|
| XSS in waypoint content | Current: strict attribute escaping + `textContent` only (no `innerHTML`). Target: JSON blob with `wp_json_encode()` |
| Direct file access | `ABSPATH` check in PHP file |
| Content injection | JSON file is developer-controlled, not user-editable |

### 9.2 ChMeetings Forms

| Concern | Mitigation |
|---------|------------|
| Spam submissions | ChMeetings CAPTCHA settings |
| Duplicate profiles | Manual linking by admin |
| Minor signups | Guardian fields in form + admin review |

### 9.3 API Keys

**No ChMeetings API keys in WordPress for MVP.**

Forms use public links/embeds. API integration (if needed later) would store keys in `wp_options` with encryption.

---

## 10. Performance

### 10.1 Targets

| Metric | Target |
|--------|--------|
| Map initial render | < 2 seconds on 3G |
| Time to interactive | < 3 seconds |
| Waypoint panel update | < 100ms |

### 10.2 Optimizations

- **Map image:** Preload, optimize with TinyPNG
- **Generated plugin:** Single PHP file, inline CSS/JS (no external requests)
- **No database queries:** All content embedded in plugin

---

## 11. Rollout Phases

### Phase 1: MVP (2-4 weeks)

- [ ] Finalize `rp-pathway-waypoints.json` with all 8 waypoints
- [ ] Refine hotspot coordinates using Builder visual tool
- [ ] Add ChMeetings form URLs to JSON
- [ ] Generate plugin via Builder
- [ ] Install and test on staging site
- [ ] Deploy to production

**Deliverable:** Visitors can explore pathway and submit interest via ChMeetings.

### Phase 2: Bilingual + Polish (2-4 weeks)

- [ ] Add Vietnamese fields to JSON schema
- [ ] Enhance Builder for language toggle
- [ ] Re-generate plugin
- [ ] Mobile UX improvements
- [ ] Accessibility audit

### Phase 3: Member Experience (Future)

- [ ] WordPress user login (optional)
- [ ] Pull "My Pathway" from ChMeetings API
- [ ] Display personal progress overlay on map
- [ ] Migrate from JSON to CPT if needed

### Phase 4: Disciple.Tools Integration (Future)

See Appendix A for placeholder scope.

---

## 12. Technical Decisions Log

| # | Decision | Rationale | Date |
|---|----------|-----------|------|
| 1 | ChMeetings is system of record | Avoid duplicate people database; leverage existing church system | Dec 2025 |
| 2 | No WordPress signups table | All intake via ChMeetings forms | Dec 2025 |
| 3 | CSS hotspots over `<map>` tags | More reliable responsive behavior; easier styling | Dec 2025 |
| 4 | No user auth for MVP | Guest-friendly; reduces complexity | Dec 2025 |
| 5 | Manual intake workflow | ChMeetings Groups API is read-only; forms + bulk actions sufficient | Dec 2025 |
| 6 | Defer Disciple.Tools to Phase 4 | Focus on core pathway experience first | Dec 2025 |
| 7 | Hard-gated prerequisites only change CTA behavior, not content visibility | Keep exploration open; gate only commitment actions | Dec 2025 |
| 8 | Generate frontend via wp-img-map-plugin-builder | Reduces custom code; content changes via JSON re-generation; can revert to hand-coded plugin if Builder proves insufficient | Dec 2025 |
| 9 | JSON file as content source for MVP | Faster iteration than CPT; migrate to CPT in Phase 2 if non-developers need to edit | Dec 2025 |
| 10 | ID prefix convention in ChMeetings labels | Format: `{track_id}: {Human Label}`. Prevents naming drift; IDs remain stable even if display text changes | Dec 2025 |
| 11 | Target: embed waypoint data as JSON blob, not HTML data attributes | Reduces XSS/escaping risk; safer for bilingual content. Current Builder uses attributes; update planned | Dec 2025 |
| 12 | Phase 3 API integration is read-only | Do not assume ChMeetings write endpoints available; personalization overlay only | Dec 2025 |

---

## 13. Open Questions

| # | Question | Owner | Status |
|---|----------|-------|--------|
| 1 | Final map artwork â€” who provides/revises? | â€” | Open |
| 2 | Exact ChMeetings form URLs for each waypoint | â€” | Open |
| 3 | Who triages form submissions (staff capacity)? | â€” | Open |
| 4 | ~~Hotspot coordinates for all 8+ waypoints~~ | George | Resolved â€” estimated in JSON, refine with Builder |
| 5 | Vietnamese content â€” who translates/reviews? | â€” | Open |
| 6 | Builder enhancements needed (tracks display, multi-CTA) | George | In Progress â€” GitHub issue created |

---

## Appendix A: Disciple.Tools Integration (Phase 4 Stub)

**Purpose:** If RP scales to multiple Missional Communities with distributed disciplemakers, Disciple.Tools provides:

- Contact assignment and dispatch workflow
- Coaching notes and activity logging
- Cross-community reporting dashboards
- Magic-link micro-apps for field workers

**Integration approach (when needed):**

1. ChMeetings remains system of record for people
2. DT mirrors key contact fields via webhook or scheduled sync
3. Store `chmeetings_person_id` as canonical identifier in DT
4. Discipleship workflows (cohorts, mentoring) managed in DT
5. Summary progress writes back to ChMeetings custom fields

**Not designed in detail until Phase 3 is complete.**

---

## Appendix B: Waypoint Content Mapping

See separate document: `prd-appendix-b-waypoint-content.md`

Maps the 8 "My Pathway" ChMeetings checkbox profile options to:
- Waypoint descriptions
- Available tracks/curricula
- Prerequisites and next steps
- ChMeetings form assignments

---

## Appendix C: JSON Data File

See: `rp-pathway-waypoints.json` and `rp-pathway-waypoints-README.md`

The JSON file is the canonical content source for MVP. It contains:
- All 8 waypoints with IDs, descriptions, prerequisites, next steps
- All tracks with track_id, format, duration, cta_url
- Hotspot coordinates (percentage-based)
- Config for panel placeholder text and CTA labels

**Workflow:** Edit JSON â†’ Run Builder â†’ Deploy generated plugin
