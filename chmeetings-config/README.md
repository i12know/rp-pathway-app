# ChMeetings Configuration

This folder tracks ChMeetings configuration for the RP Pathway system.

## The Problem

ChMeetings doesn't have exportable configuration files. Everything is configured through a web UI.

## The Solution

**Keep it simple:** Screenshots + a journal.

```
chmeetings-config/
+-- README.md (this file)
+-- CONFIGURATION_JOURNAL.md    # What we did and when
+-- CONFIGURATION_REFERENCE.md  # What to create (copy-paste)
+-- screenshots/                # Visual proof of configuration
    +-- 2025-12-25-my-pathway-field.png
    +-- 2025-12-25-groups-list.png
    +-- ...
```

## How This Works

### When Setting Up ChMeetings

1. **Read** `CONFIGURATION_REFERENCE.md` - tells you what to create
2. **Do the work** in ChMeetings admin
3. **Take screenshots** as you go
4. **Save** screenshots to `screenshots/YYYY-MM-DD-description.png`
5. **Update** `CONFIGURATION_JOURNAL.md` with what you did
6. **Commit** to Git

### When Something Changes

1. **Update** ChMeetings first
2. **Screenshot** the change
3. **Add entry** to journal
4. **Commit**

### Quarterly Audit

Every 3 months:
1. **Log into** ChMeetings
2. **Compare** actual config to reference doc
3. **Take new** screenshots if anything changed
4. **Update** journal with findings
5. **Commit**

## What's in Each File

| File | Purpose |
|------|---------|
| `CONFIGURATION_REFERENCE.md` | **Copy-paste guide** - exact field names, options, etc. |
| `CONFIGURATION_JOURNAL.md` | **Timeline log** - what we did, when, who, screenshots |
| `screenshots/` | **Visual proof** - what it actually looks like |

## Real-Life Workflow Example

**Scenario:** You need to add a new curriculum track

```bash
# 1. Update the reference doc
vim chmeetings-config/CONFIGURATION_REFERENCE.md
# Add "New Track Name" to lists

# 2. Commit your plan
git add chmeetings-config/CONFIGURATION_REFERENCE.md
git commit -m "ChMeetings: Plan to add New Track"

# 3. Make changes in ChMeetings
# - Add to "Curriculum Completed" field
# - Add to "Verified to Lead" field
# - Create new Group
# - Take screenshots

# 4. Save screenshots
# Save as: chmeetings-config/screenshots/2025-12-26-new-track-added.png

# 5. Update journal
vim chmeetings-config/CONFIGURATION_JOURNAL.md
# Add entry with date, what you did, screenshot reference

# 6. Commit the actual work
git add chmeetings-config/
git commit -m "ChMeetings: Added New Track configuration"
```

## Why This Works

✅ **Simple** - Just screenshots and notes  
✅ **Realistic** - Matches how SaaS tools actually work  
✅ **Maintainable** - Anyone can take a screenshot  
✅ **Version controlled** - Git tracks changes over time  
✅ **Auditable** - Can see what changed when  
✅ **Recoverable** - If config is lost, we have screenshots  

## Tips

**Good screenshots:**
- Show full browser window (includes URL)
- Show all options/settings visible
- Use consistent naming: `YYYY-MM-DD-what-it-is.png`

**Good journal entries:**
- Date + Who + What + Screenshot references
- Keep it informal and clear
- Focus on "what changed" not "how to do it"

**Don't overthink it:**
- This is documentation, not code
- It's okay to be brief
- It's okay to be informal
- Future you just needs to know what was configured

## Common Questions

**Q: Should we commit screenshots?**  
A: Yes! They're small and valuable documentation.

**Q: What if screenshots show sensitive data?**  
A: Blur it out before committing. Or just screenshot the field names, not the data.

**Q: How often should we audit?**  
A: Quarterly, or when something seems off.

**Q: What if we forget to screenshot?**  
A: Log into ChMeetings, screenshot it now, add to journal with a note.

**Q: Can we automate this?**  
A: Maybe someday if ChMeetings has an API. For now, manual is fine.

---

This is how people **actually** document SaaS configuration in real life. Keep it simple!

**Last Updated:** 2025-12-25
