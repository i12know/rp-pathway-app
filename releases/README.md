# Plugin Releases

This directory contains distributable plugin ZIP files for different versions.

## Directory Structure

```
releases/
+-- latest/                    # Current production release
|   +-- rp-pathway.zip        # Always the newest stable version
|
+-- v1.0.0/                    # Version-specific releases
|   +-- rp-pathway-v1.0.0.zip
|   +-- RELEASE_NOTES.md
|
+-- v1.0.1/
|   +-- rp-pathway-v1.0.1.zip
|   +-- RELEASE_NOTES.md
|
+-- README.md (this file)
```

## Creating a Release

### Step 1: Generate/Build Plugin

**For generated-only plugin (Phase 1):**
```bash
# Generate plugin using Builder
cd wp-img-map-plugin-builder
npm run build -- \
  --data ../rp-pathway/data/rp-pathway-waypoints.json \
  --image ../rp-pathway/assets/pathway-map.png \
  --output ../rp-pathway/src/generated/wp-image-map-rp-pathway

# Create ZIP
cd ../rp-pathway/src/generated
zip -r ../../releases/latest/rp-pathway.zip wp-image-map-rp-pathway/
```

**For combined plugin (Phase 2+):**
```bash
# Run build script
./src/custom/build-scripts/build-plugin.sh

# Output will be in releases/latest/
```

### Step 2: Test Release

```bash
# Upload to staging WordPress
# Test all functionality
# Get approval from stakeholders
```

### Step 3: Version and Tag

```bash
# Create version-specific directory
mkdir -p releases/v1.0.0

# Copy ZIP
cp releases/latest/rp-pathway.zip releases/v1.0.0/rp-pathway-v1.0.0.zip

# Create release notes
cat > releases/v1.0.0/RELEASE_NOTES.md << 'EOF'
# Release v1.0.0

**Date:** 2025-12-25  
**Type:** Initial Release

## Changes
- Initial MVP release
- Interactive pathway map with 8 waypoints
- Guest-friendly signup forms
- 20+ curriculum tracks

## Installation
1. Upload ZIP to WordPress
2. Activate plugin
3. Add shortcode [wp-map-rp-pathway] to page

## Requirements
- WordPress 5.8+
- PHP 7.4+

## Known Issues
- None

## Upgrade Notes
- First release, no upgrade needed
EOF

# Update CHANGELOG.md at root
# Commit changes
git add releases/v1.0.0/
git add CHANGELOG.md
git commit -m "Release v1.0.0: Initial MVP"

# Tag release
git tag -a v1.0.0 -m "Release v1.0.0: Initial MVP"
git push origin main --tags
```

### Step 4: Create GitHub Release

On GitHub.com:
1. Go to Releases → Draft a new release
2. Choose tag: `v1.0.0`
3. Release title: `v1.0.0 - Initial MVP Release`
4. Description: Copy from `releases/v1.0.0/RELEASE_NOTES.md`
5. Attach: `releases/v1.0.0/rp-pathway-v1.0.0.zip`
6. Click "Publish release"

### Step 5: Deploy to Production

```bash
# Download from GitHub Releases or use local ZIP
# Upload to WordPress production site
# Activate and test
# Notify stakeholders
```

## Version Numbering

Use [Semantic Versioning](https://semver.org/):

**Format:** MAJOR.MINOR.PATCH (e.g., 1.2.3)

- **MAJOR** (1.x.x): Breaking changes, major new features
- **MINOR** (x.1.x): New features, backwards-compatible
- **PATCH** (x.x.1): Bug fixes, small updates

**Examples:**
- `1.0.0` - Initial MVP release
- `1.1.0` - Added Vietnamese language support
- `1.1.1` - Fixed hotspot alignment bug
- `2.0.0` - Added user authentication (breaking change)

## Release Types

### Alpha/Beta (Pre-release)

For testing before stable release:

```bash
# Version: 1.1.0-alpha.1
mkdir releases/v1.1.0-alpha.1
# Mark as "Pre-release" on GitHub
```

Use for:
- Testing new features
- Staging deployments
- Stakeholder review

### Stable Release

Production-ready versions:
- Fully tested
- Documented
- Approved by stakeholders

### Hotfix Release

Urgent bug fixes:

```bash
# Version: 1.0.1 (patch bump)
# Fast-track testing
# Deploy immediately
```

## Release Checklist

Before creating a release:

- [ ] All features working in staging
- [ ] No console errors
- [ ] Mobile responsive
- [ ] Tested on target WordPress version
- [ ] Security review (if code changed)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] Version numbers updated in code
- [ ] Stakeholder approval

## GitHub Releases vs. Local ZIP

### GitHub Releases (Recommended)
**Use for:**
- ✅ Version history
- ✅ Public distribution
- ✅ Automatic notifications
- ✅ Release notes visibility

**How to access:**
```bash
# Download specific version
curl -L https://github.com/redemptionpoint/rp-pathway/releases/download/v1.0.0/rp-pathway-v1.0.0.zip -o rp-pathway.zip
```

### Local ZIPs
**Use for:**
- ✅ Quick testing
- ✅ Staging deployments
- ✅ Development iterations

**Note:** Don't commit ZIPs to Git (use .gitignore). Only commit the release notes.

## What's Ignored in Git

Add to `.gitignore`:
```gitignore
# ZIP files
/releases/**/*.zip

# But keep release notes
!/releases/**/RELEASE_NOTES.md
!/releases/**/README.md

# Keep directory structure
!/releases/latest/
!/releases/v*/
```

This keeps version control lightweight while preserving documentation.

## Rollback Procedure

If a release has critical issues:

```bash
# Download previous stable version from GitHub Releases
curl -L https://github.com/redemptionpoint/rp-pathway/releases/download/v1.0.0/rp-pathway-v1.0.0.zip -o rp-pathway.zip

# Upload to WordPress
# Deactivate problematic version
# Activate stable version

# Tag issue in GitHub
git tag -a v1.0.1-broken -m "Rollback: Critical bug in v1.0.1"
git push origin v1.0.1-broken

# Create hotfix
# Release v1.0.2 with fix
```

## Distribution Channels

### Primary: WordPress Admin Upload
Users download ZIP from GitHub Releases and upload via WordPress admin.

### Future: WordPress.org (Optional)
If approved, could distribute through official WordPress plugin directory.

Requirements:
- GPL-compatible license
- Security review
- Coding standards compliance

### Internal: Staging Sites
Keep `releases/latest/` updated for automatic staging deployments.

## Archive Policy

### Keep All Releases
- Never delete version directories
- Maintain full history
- Helpful for debugging legacy issues

### Cleanup Old Pre-releases
After stable release, can delete alpha/beta versions:
```bash
# Delete from filesystem
rm -rf releases/v1.1.0-alpha.*

# Delete from GitHub (via web interface)
```

## Automation (Future)

Consider GitHub Actions for automated releases:

```yaml
# .github/workflows/release.yml
name: Create Release
on:
  push:
    tags:
      - 'v*'
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build plugin
        run: ./src/custom/build-scripts/build-plugin.sh
      - name: Create Release
        uses: actions/create-release@v1
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
```

## Getting Help

- **Semantic Versioning:** https://semver.org/
- **GitHub Releases:** https://docs.github.com/en/repositories/releasing-projects-on-github

---

**Current Status:** No releases yet  
**First Release:** Pending (after plugin generation)  
**Latest Stable:** N/A
