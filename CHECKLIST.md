# Pre-GitHub Checklist

Use this checklist to ensure everything is ready before publishing to GitHub.

## ✅ File Verification

### Documentation Files
- [ ] `README.md` - Main project overview exists
- [ ] `CONTRIBUTING.md` - Workflow documentation exists
- [ ] `CHANGELOG.md` - Version history exists
- [ ] `SETUP.md` - GitHub setup instructions exist
- [ ] `.gitignore` - Excludes temporary files

### Docs Directory
- [ ] `docs/prd-part1-product-requirements.md` - Product requirements
- [ ] `docs/prd-part2-system-architecture.md` - System architecture
- [ ] `docs/prd-appendix-b-waypoint-content.md` - Waypoint content
- [ ] `docs/roadmap.pdf` - Visual roadmap PDF

### Data Directory
- [ ] `data/rp-pathway-waypoints.json` - Waypoint data (valid JSON)
- [ ] `data/rp-pathway-waypoints-README.md` - Data schema docs

### Assets Directory
- [ ] `assets/pathway-map.png` - Map image (1080×1080)
- [ ] Image file size < 500KB (optimized)

### Source Code Directories
- [ ] `src/generated/README.md` - Instructions for generated code
- [ ] `src/generated/.gitkeep` - Directory tracked in Git
- [ ] `src/custom/README.md` - Instructions for custom code
- [ ] `src/custom/.gitkeep` - Directory tracked in Git

### Releases Directory
- [ ] `releases/README.md` - Release management documentation
- [ ] `releases/latest/.gitkeep` - Directory tracked in Git

### ChMeetings Configuration
- [ ] `chmeetings-config/README.md` - Approach explanation
- [ ] `chmeetings-config/CONFIGURATION_REFERENCE.md` - What to create
- [ ] `chmeetings-config/CONFIGURATION_JOURNAL.md` - Change log
- [ ] `chmeetings-config/screenshots/.gitkeep` - Directory tracked in Git

## ✅ Content Verification

### JSON Data File
- [ ] Valid JSON syntax (test with jsonlint.com)
- [ ] All 8 waypoints present
- [ ] All track IDs use lowercase-kebab-case
- [ ] Hotspot coordinates are percentages (0-100)
- [ ] No duplicate waypoint_id or track_id values

### Sensitive Data Check
- [ ] NO API keys in files
- [ ] NO passwords in files
- [ ] NO personal email addresses
- [ ] NO ChMeetings admin credentials
- [ ] ChMeetings form URLs can be empty (will add later)

### Map Image
- [ ] Dimensions: 1080 × 1080 pixels
- [ ] Format: PNG
- [ ] File size: < 500KB
- [ ] Image displays correctly when opened

## ✅ Documentation Review

### README.md
- [ ] Project title and description
- [ ] Current status section accurate
- [ ] Contact information placeholders (fill in or remove)
- [ ] All internal links work (docs/, data/, etc.)

### CONTRIBUTING.md
- [ ] Workflow steps are clear
- [ ] Builder repository URL is correct
- [ ] ChMeetings integration instructions accurate

### CHANGELOG.md
- [ ] Version 1.0.0 date is correct (today's date)
- [ ] Initial release notes are accurate
- [ ] Future phases outlined

## ✅ GitHub Preparation

### Repository Settings
- [ ] Decided on repository name: `rp-pathway`
- [ ] Decided on visibility: Private (recommended)
- [ ] Organization account ready (or personal account)
- [ ] GitHub credentials ready

### Collaborators Identified
- [ ] Project lead name/email
- [ ] Technical lead name/email  
- [ ] Content editors list
- [ ] Stakeholders list

### Optional Setup
- [ ] Issue templates prepared (bug, content update, feature)
- [ ] Project board planned (optional)
- [ ] Wiki pages planned (optional)

## ✅ Next Steps After GitHub Upload

### Immediate (Week 1)
- [ ] Add all collaborators with appropriate permissions
- [ ] Enable branch protection on `main`
- [ ] Create first issue: "Add ChMeetings form URLs"
- [ ] Create second issue: "Refine hotspot coordinates"

### Short Term (Weeks 2-4)
- [ ] Create ChMeetings forms
- [ ] Add form URLs to JSON
- [ ] Generate plugin using Builder
- [ ] Test on staging WordPress site

### Medium Term (Phase 1 Launch)
- [ ] Configure ChMeetings custom fields
- [ ] Create ChMeetings groups for all tracks
- [ ] Deploy plugin to production
- [ ] Tag v1.0.0 release

## 🔍 Final Pre-Push Verification

Run these commands from your `rp-pathway-github-prep` directory:

```bash
# Check file structure
ls -la
ls -la docs/
ls -la data/
ls -la assets/

# Validate JSON
cat data/rp-pathway-waypoints.json | python3 -m json.tool > /dev/null && echo "✅ JSON is valid" || echo "❌ JSON is invalid"

# Check image
file assets/pathway-map.png

# Count waypoints
cat data/rp-pathway-waypoints.json | grep -o '"waypoint_id"' | wc -l

# Count tracks
cat data/rp-pathway-waypoints.json | grep -o '"track_id"' | wc -l

# Check for sensitive data patterns
grep -r "password\|api_key\|secret\|credential" . --exclude-dir=.git || echo "✅ No sensitive data found"

# Verify no version numbers in filenames (except in CHANGELOG.md)
find . -type f -name "*-v[0-9]*" ! -path "./.git/*" && echo "⚠️  Found versioned filenames - consider removing version suffixes" || echo "✅ No versioned filenames"
```

Expected output:
- ✅ JSON is valid
- ✅ 8 waypoints
- ✅ 20+ tracks  
- ✅ No sensitive data found
- ✅ pathway-map.png is PNG image data, 1080 x 1080

## 📋 Post-Upload Verification

After pushing to GitHub, verify:

```bash
# Clone your repository to a temp location
cd /tmp
git clone https://github.com/redemptionpoint/rp-pathway.git
cd rp-pathway

# Verify structure
ls -la
cat README.md
cat data/rp-pathway-waypoints.json | head -20

# Check image in browser
open assets/pathway-map.png
```

On GitHub.com:
- [ ] README displays correctly on homepage
- [ ] Map image preview works in assets/
- [ ] All markdown files render properly
- [ ] No broken internal links

## ✨ You're Ready!

If all boxes are checked, you're ready to initialize Git and push to GitHub.

See `SETUP.md` for step-by-step instructions.

---

**Last updated:** December 25, 2025
