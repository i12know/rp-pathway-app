# Quick Reference: Where Does It Go?

A simple guide to know where to put or find files in the RP Pathway repository.

## 📝 I want to...

### ...update waypoint content
**→** Edit `data/rp-pathway-waypoints.json`  
Then regenerate the plugin.

### ...update the map image
**→** Replace `assets/pathway-map.png`  
Then regenerate the plugin.

### ...see the product requirements
**→** Read `docs/prd-part1-product-requirements.md`

### ...understand the technical architecture
**→** Read `docs/prd-part2-system-architecture.md`

### ...see all the waypoint details
**→** Read `docs/prd-appendix-b-waypoint-content.md`

### ...understand the data structure
**→** Read `data/rp-pathway-waypoints-README.md`

### ...generate the WordPress plugin
**→** Follow instructions in `src/generated/README.md`  
Output goes in `src/generated/wp-image-map-rp-pathway/`

### ...add custom PHP/JS functionality
**→** Create files in `src/custom/`  
See `src/custom/README.md` for guidance

### ...create a release ZIP file
**→** Follow instructions in `releases/README.md`  
Put ZIPs in `releases/v1.x.x/` (version-specific)  
Update `releases/latest/` (current stable)

### ...learn the content update workflow
**→** Read `CONTRIBUTING.md`

### ...configure ChMeetings (custom fields, forms, groups)
**→** Read `chmeetings-config/CONFIGURATION_REFERENCE.md` for what to create  
**→** Log changes in `chmeetings-config/CONFIGURATION_JOURNAL.md`  
**→** Save screenshots to `chmeetings-config/screenshots/`

### ...see what's configured in ChMeetings
**→** Read `chmeetings-config/CONFIGURATION_JOURNAL.md`  
**→** Look at screenshots in `chmeetings-config/screenshots/`

### ...set up GitHub for the first time
**→** Read `SETUP.md`

### ...see what changed between versions
**→** Read `CHANGELOG.md`

### ...understand source code organization
**→** Read `docs/source-code-structure.md`

## 📁 Directory Cheat Sheet

```
+-- docs/           → All documentation (PRD, architecture, specs)
+-- data/           → JSON source data (waypoints, tracks)
+-- assets/         → Media files (map image)
+-- chmeetings-config/ → ChMeetings setup tracking (screenshots + journal)
+-- src/
|   +-- generated/  → Builder output (WordPress plugin)
|   +-- custom/     → Hand-coded additions (Phase 2+)
+-- releases/       → Distributable plugin ZIPs
```

## 🔄 Typical Workflows

### Workflow 1: Update Content
```
1. Edit data/rp-pathway-waypoints.json
2. Run Builder → generates src/generated/wp-image-map-rp-pathway/
3. Create ZIP → goes in releases/latest/
4. Upload to WordPress
```

### Workflow 2: Add New Feature (Phase 2+)
```
1. Create code in src/custom/
2. Combine with generated code
3. Create ZIP → goes in releases/v1.x.x/
4. Test on staging
5. Deploy to production
```

### Workflow 3: Create Release
```
1. Update CHANGELOG.md
2. Create release ZIP in releases/v1.x.x/
3. Write RELEASE_NOTES.md
4. Git tag and push
5. Create GitHub Release
```

## 🚫 Common Mistakes

### ❌ Don't put generated plugin at repo root
**Wrong:** `rp-pathway/wp-image-map-rp-pathway/`  
**Right:** `rp-pathway/src/generated/wp-image-map-rp-pathway/`

### ❌ Don't edit generated code directly
**Wrong:** Edit `src/generated/wp-image-map-rp-pathway/style.css`  
**Right:** Change JSON, then regenerate

### ❌ Don't commit ZIP files
**Wrong:** `git add releases/v1.0.0/rp-pathway.zip`  
**Right:** Use GitHub Releases for distribution

### ❌ Don't put custom code in generated/
**Wrong:** `src/generated/wp-image-map-rp-pathway/my-feature.php`  
**Right:** `src/custom/rp-pathway-core/my-feature.php`

## 📋 File Type Index

### Source Data
- `data/rp-pathway-waypoints.json` - All waypoint/track content

### Generated Code
- `src/generated/wp-image-map-rp-pathway/` - Auto-generated plugin

### Custom Code (Phase 2+)
- `src/custom/rp-pathway-core/` - Hand-coded features

### Documentation
- `docs/*.md` - Product & technical docs
- `docs/roadmap.pdf` - Visual roadmap

### Assets
- `assets/pathway-map.png` - The map image

### Releases
- `releases/v1.x.x/*.zip` - Versioned plugin releases
- `releases/latest/*.zip` - Current stable release

### Repository Config
- `.gitignore` - Files to exclude
- `README.md` - Project overview
- `CONTRIBUTING.md` - Workflow guide
- `CHANGELOG.md` - Version history
- `SETUP.md` - GitHub setup
- `CHECKLIST.md` - Pre-publish checks

## 🎯 Quick Decision Tree

**I have a...**

**Waypoint/Track update**  
→ `data/rp-pathway-waypoints.json`

**Map design change**  
→ `assets/pathway-map.png`

**Documentation update**  
→ `docs/*.md`

**Bug fix in generated code**  
→ Fix in Builder, then regenerate  
→ OR: Fork to `src/custom/` if Builder can't fix

**New feature (PHP/JS)**  
→ `src/custom/rp-pathway-core/`

**Release package**  
→ `releases/v1.x.x/`

**ChMeetings configuration**  
→ Take screenshot → save to `chmeetings-config/screenshots/`  
→ Update `chmeetings-config/CONFIGURATION_JOURNAL.md`

## 💡 Pro Tips

1. **Always start with data**  
   Content lives in JSON → everything else is generated or derived

2. **README files are your friends**  
   Every directory has a README explaining its purpose

3. **Don't fight the structure**  
   There's a reason for the separation - it keeps things clean

4. **When in doubt, ask**  
   Check the relevant README or ask the project lead

## 🔍 Finding Things

### By Phase

**Phase 1 (MVP) - You need:**
- `data/` - Edit content
- `src/generated/` - Generated plugin
- `releases/` - Distribution

**Phase 2+ - You also need:**
- `src/custom/` - Custom features
- Build scripts - Combine code

### By Role

**Content Editor:**
- `data/rp-pathway-waypoints.json`
- `CONTRIBUTING.md`

**Developer:**
- `src/generated/` and `src/custom/`
- `docs/source-code-structure.md`

**Project Manager:**
- `docs/prd-*.md`
- `CHANGELOG.md`
- `releases/`

**Stakeholder:**
- `README.md`
- `docs/roadmap.pdf`

---

**Still confused?** Check the main README.md or ask for help!

**Last Updated:** December 25, 2025
