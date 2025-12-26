# ChMeetings Configuration Journal

This is a **simple log** of what we configure in ChMeetings for the RP Pathway system.

Since ChMeetings doesn't export configuration files, we keep screenshots and notes here.

## 📸 How to Use This

When you configure something in ChMeetings:

1. **Take screenshots** as you go
2. **Save to** `screenshots/YYYY-MM-DD-description.png`
3. **Add entry below** with date, what you did, and screenshot references
4. **Commit to Git**

That's it!

---

## Configuration Log

### 2025-12-25 - Initial Setup Needed

**Status:** ⏳ Not yet configured

**What needs to be created:**

1. **Custom Fields** (in Admin > Settings > Custom Fields)
   - [ ] "My Pathway" (checkbox, 8 options - see below)
   - [ ] "Curriculum Completed" (checkbox, 20 options - see below)
   - [ ] "Verified to Lead" (checkbox, staff-only, same 20 options)

2. **Forms** (in Admin > Forms)
   - [ ] "Join a Curriculum Group" (primary signup form)
   - [ ] "Request Materials to Mentor" (for companions)
   - [ ] "Express Interest" (generic fallback)

3. **Groups** (in Admin > Groups)
   - [ ] One group per curriculum track (20 groups total)
   - [ ] Disable Group Chat for all
   - [ ] Set Group Leader = Disciplemaker

**Reference:**
- See `CONFIGURATION_REFERENCE.md` for exact field names and options
- All track IDs in `data/rp-pathway-waypoints.json`

---

### YYYY-MM-DD - Custom Fields Created

**Who:** [Your name]  
**What:** Created the three custom fields in ChMeetings

**Steps taken:**
1. Logged into ChMeetings Admin
2. Went to Settings > Custom Fields
3. Created "My Pathway" field:
   - Type: Checkbox (multi-select)
   - Visibility: Members and Staff
   - Added 8 waypoint options
4. Created "Curriculum Completed" field:
   - Type: Checkbox (multi-select)
   - Visibility: Members and Staff
   - Added 20 track options
5. Created "Verified to Lead" field:
   - Type: Checkbox (multi-select)
   - Visibility: Staff Only
   - Added same 20 track options
6. Tested in a member profile - all working

**Screenshots:**
- `screenshots/2025-12-25-my-pathway-field.png`
- `screenshots/2025-12-25-curriculum-completed-field.png`
- `screenshots/2025-12-25-verified-to-lead-field.png`
- `screenshots/2025-12-25-test-profile.png`

**Issues/Notes:**
- Options appear in alphabetical order (can't control)
- "Verified to Lead" correctly hidden from members

**Next:** Create forms

---

### YYYY-MM-DD - Forms Created

**Who:** [Your name]  
**What:** Created signup forms and captured URLs

**Forms created:**

1. **Join a Curriculum Group**
   - URL: `https://rpcommunity.churchcenter.com/people/forms/123456`
   - Fields: Name, Email, Phone, Language, Curriculum (dropdown), Status, Notes
   - Screenshot: `screenshots/2025-12-XX-join-group-form.png`

2. **Request Materials to Mentor**
   - URL: `https://rpcommunity.churchcenter.com/people/forms/123457`
   - Fields: Name, Email, Phone, Mentee names, Track, Quantity
   - Screenshot: `screenshots/2025-12-XX-request-materials-form.png`

3. **Express Interest**
   - URL: `https://rpcommunity.churchcenter.com/people/forms/123458`
   - Fields: Name, Email, Phone, Waypoint, Notes
   - Screenshot: `screenshots/2025-12-XX-express-interest-form.png`

**Next steps:**
- [ ] Add form URLs to `data/rp-pathway-waypoints.json` as `cta_url`
- [ ] Test form submissions
- [ ] Create follow-up workflow for staff

---

### YYYY-MM-DD - Groups Created

**Who:** [Your name]  
**What:** Created curriculum groups in ChMeetings

**Groups created:** (20 total)
- Gospel of John (Life Issues)
- The Life and Teaching of Jesus
- Just for Starters
- [... list all 20]

**Settings for all groups:**
- Group Chat: Disabled
- Privacy: Private (invite only)
- Group Leader: TBD (assigned when companion available)

**Screenshots:**
- `screenshots/2025-12-XX-groups-list.png`
- `screenshots/2025-12-XX-group-settings-example.png`

**Notes:**
- Group names match JSON track names exactly
- Can add members manually or via bulk upload

---

### YYYY-MM-DD - Form Submission Workflow Documented

**Who:** [Your name]  
**What:** Documented the manual workflow for processing form submissions

**Workflow:**
1. Daily: Check Forms > Submissions for new signups
2. Create or link to person profile
3. Update custom fields based on submission
4. Add to appropriate Group
5. Create follow-up task for staff
6. If companion offer: verify completion before marking "Verified to Lead"

**Screenshot:**
- `screenshots/2025-12-XX-form-submission-workflow.png`

**Assigned to:** [Staff member name]

---

### YYYY-MM-DD - First Configuration Audit

**Who:** [Your name]  
**What:** Verified Git documentation matches live ChMeetings

**Checked:**
- [x] All custom fields present and correct
- [x] All form URLs working
- [x] All groups created
- [ ] Minor discrepancy: [describe]

**Screenshots:**
- `screenshots/2025-12-XX-audit-fields.png`

**Updates needed:**
- Updated CONFIGURATION_REFERENCE.md with [specific change]

---

## 📋 Quick Reference

**What we track in ChMeetings:**

| Component | Count | Screenshot Pattern |
|-----------|-------|-------------------|
| Custom Fields | 3 | `YYYY-MM-DD-[field-name]-field.png` |
| Forms | 3 | `YYYY-MM-DD-[form-name]-form.png` |
| Groups | 20 | `YYYY-MM-DD-groups-*.png` |
| Automations | TBD | `YYYY-MM-DD-automation-*.png` |

**Screenshot naming convention:**
```
YYYY-MM-DD-[component]-[description].png

Examples:
2025-12-25-my-pathway-field.png
2025-12-25-join-group-form-settings.png
2025-12-25-rooted-group-settings.png
```

**Git workflow:**
```bash
# After making changes in ChMeetings:
git add chmeetings-config/screenshots/
git add chmeetings-config/CONFIGURATION_JOURNAL.md
git commit -m "ChMeetings: Created custom fields"
git push
```

---

## 🔍 Quarterly Audit Checklist

Every 3 months, verify configuration hasn't drifted:

- [ ] Log into ChMeetings Admin
- [ ] Check custom fields match reference doc
- [ ] Check forms still exist and URLs unchanged
- [ ] Check groups still exist
- [ ] Take fresh screenshots if anything changed
- [ ] Update this journal with findings
- [ ] Commit changes to Git

---

## 💡 Tips

**Good screenshot practices:**
- Include the full browser window (shows URL)
- Make sure all relevant fields are visible
- Use descriptive filenames
- Take "before" and "after" shots when changing config

**When to update the log:**
- Created something new
- Changed existing configuration
- Found a discrepancy
- Completed quarterly audit
- Someone asked "how is this configured?"

**Don't overthink it:**
- This is a journal, not code
- It's okay to be informal
- Date + What + Screenshot = enough
- Future you will thank present you

---

**Last Updated:** 2025-12-25  
**Last Audit:** Not yet performed  
**Maintained by:** [Your name/team]
