# ChMeetings Configuration Reference

This document lists **exactly what** to create in ChMeetings.

Copy and paste from here when setting up fields and forms.

---

## Custom Fields

### Field 1: My Pathway

**Field Type:** Checkbox (multi-select)  
**Visibility:** Members and Staff  
**Required:** No

**Options (exactly 8):**
```
Read through Jesus' Life
Understand Faith Foundations
Commit to Jesus + a Church
Establish Spiritual Rhythms
Live the Gospel in Life
Become a Disciplemaker
Develop Ministry Skills
Multiply Gospel Community
```

---

### Field 2: Curriculum Completed

**Field Type:** Checkbox (multi-select)  
**Visibility:** Members and Staff  
**Required:** No

**Options (exactly 20):**
```
Gospel of John (Life Issues)
The Life and Teaching of Jesus
Just for Starters
8 Habits for Growth
Experiencing God
Purpose Driven Life
Rooted
RPMs-TEAMS Growth-Groups
Gospel in Life
40-Day Disciple-Making Journey
4 Chairs Discipleship
Spiritual Gifts Assessment
Lay Preaching Course
Evangelism Training
Care & Counsel Basics
Leadership Essentials
Ministry Skills Workshops
SonLife Strategy
Foundation of Ministry
Coaching Cohort on Foundation of Ministry
```

---

### Field 3: Verified to Lead

**Field Type:** Checkbox (multi-select)  
**Visibility:** **Staff Only** ⚠️  
**Required:** No

**Options:** Same 20 as "Curriculum Completed" above

---

## Groups

Create one group for each track. Settings for ALL groups:
- **Privacy:** Private (invite only)
- **Group Chat:** Disabled ❌
- **Member Visibility:** Members can see other members

**Group Names (exactly 20):**
```
Gospel of John (Life Issues)
The Life and Teaching of Jesus
Just for Starters
8 Habits for Growth
Experiencing God
Purpose Driven Life
Rooted
RPMs-TEAMS Growth-Groups
Gospel in Life
40-Day Disciple-Making Journey
4 Chairs Discipleship
Spiritual Gifts Assessment
Lay Preaching Course
Evangelism Training
Care & Counsel Basics
Leadership Essentials
Ministry Skills Workshops
SonLife Strategy
Foundation of Ministry
Coaching Cohort on Foundation of Ministry
```

**Note:** Group names MUST match "Curriculum Completed" options exactly.

---

## Forms

### Form 1: Join a Curriculum Group

**Purpose:** Primary signup form (linked from pathway map)

**Fields:**

| Field | Type | Required | Options/Placeholder |
|-------|------|----------|-------------------|
| Full Name | Text | Yes | "Your full name" |
| Email | Email | Yes | "your@email.com" |
| Phone | Phone | Yes | "(555) 123-4567" |
| Preferred Language | Radio | Yes | English / Vietnamese |
| Curriculum Group | Dropdown | Yes | (All 20 group names) |
| Your Status | Radio | Yes | "Want to go through it" / "Completed and can help" |
| Who helped you? | Text | No | (Show only if "Completed") |
| Preferred Meeting Times | Textarea | No | "E.g., Weekday evenings" |
| Notes | Textarea | No | "Anything else?" |

**Confirmation Message:**
```
Thank you! We've received your interest.

A staff member will contact you within 48 hours to connect you with a group or companion.
```

---

### Form 2: Request Materials to Mentor

**Purpose:** Companions request physical curriculum materials

**Fields:**

| Field | Type | Required |
|-------|------|----------|
| Your Name | Text | Yes |
| Email | Email | Yes |
| Phone | Phone | Yes |
| Mentee Name(s) | Textarea | Yes |
| Curriculum Track | Dropdown | Yes |
| Number of Materials | Number | Yes |
| Preferred Meeting Times | Textarea | No |
| Notes | Textarea | No |

**Curriculum Track options (tracks with physical materials):**
```
Gospel of John (Life Issues)
Just for Starters
Rooted
Gospel in Life
40-Day Disciple-Making Journey
```

---

### Form 3: Express Interest (Generic)

**Purpose:** Fallback for general inquiries

**Fields:**

| Field | Type | Required |
|-------|------|----------|
| Full Name | Text | Yes |
| Email | Email | Yes |
| Phone | Phone | No |
| Waypoint of Interest | Dropdown | Yes |
| How can we help? | Textarea | Yes |

**Waypoint options:**
```
Meeting Jesus
Starting Foundations
Baptism & Membership
Establishing Rhythms
Living the Gospel
Changing Lives
Discovering Gifts & Getting Equipped
Advancing God's Movement
```

---

## Form URLs

After creating forms, capture the URLs and add them here:

```
Join a Curriculum Group: [URL]
Request Materials: [URL]
Express Interest: [URL]
```

Then add to `data/rp-pathway-waypoints.json` as `cta_url` for each track.

---

## Standard Fields (Should Already Exist)

These are built-in ChMeetings fields we use:

- **Baptized Date** (Date)
- **Membership Date** (Date)
- **Membership Renewal Date** (Date)

If any are missing, create them.

---

## Quick Copy-Paste Checklist

When setting up ChMeetings:

- [ ] Custom field: My Pathway (8 options)
- [ ] Custom field: Curriculum Completed (20 options)
- [ ] Custom field: Verified to Lead (20 options, staff only)
- [ ] Form: Join a Curriculum Group
- [ ] Form: Request Materials to Mentor
- [ ] Form: Express Interest
- [ ] Groups: 20 curriculum groups
- [ ] Capture form URLs
- [ ] Add URLs to JSON file
- [ ] Screenshot everything
- [ ] Update CONFIGURATION_JOURNAL.md

---

**Source of Truth:** `data/rp-pathway-waypoints.json`  
**Last Updated:** 2025-12-25
