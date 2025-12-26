# GitHub Repository Setup Guide

Follow these steps to publish the RP Pathway project to GitHub.

## Prerequisites

1. **GitHub account** with permissions to create repositories for Redemption Point
2. **Git installed** locally
3. **Command line access** (Terminal on Mac/Linux, Git Bash on Windows)

## Step-by-Step Setup

### 1. Create GitHub Repository

**Option A: Via GitHub Web Interface**
1. Go to https://github.com/new (or your organization's GitHub)
2. Repository name: `rp-pathway`
3. Description: "Interactive discipleship pathway map for Redemption Point Church"
4. Visibility: **Private** (recommended for church project)
5. **Do NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

**Option B: Via GitHub CLI**
```bash
# If you have GitHub CLI installed
gh repo create redemptionpoint/rp-pathway --private --description "Interactive discipleship pathway map"
```

### 2. Initialize Local Repository

Navigate to your prepared files:
```bash
cd /path/to/rp-pathway-github-prep
```

Initialize Git:
```bash
git init
git add .
git commit -m "Initial commit: RP Pathway MVP documentation and data"
```

### 3. Connect to GitHub

Add your GitHub repository as remote:
```bash
# Replace with your actual GitHub repository URL
git remote add origin https://github.com/redemptionpoint/rp-pathway.git

# Or using SSH (if you have SSH keys configured):
git remote add origin git@github.com:redemptionpoint/rp-pathway.git
```

Verify the remote:
```bash
git remote -v
```

### 4. Push to GitHub

Push your initial commit:
```bash
git branch -M main
git push -u origin main
```

### 5. Verify Upload

Visit your repository on GitHub:
```
https://github.com/redemptionpoint/rp-pathway
```

You should see:
- ✅ README.md displayed on the homepage
- ✅ Three folders: `docs/`, `data/`, `assets/`
- ✅ All documentation files
- ✅ Map image visible in assets

## Repository Configuration

### Set Default Branch Protection

Protect the `main` branch from accidental changes:

1. Go to: Settings → Branches → Branch protection rules
2. Add rule for `main`:
   - ✅ Require pull request before merging
   - ✅ Require approvals (at least 1)
   - ✅ Dismiss stale reviews when new commits are pushed
   - ✅ Include administrators (optional)

### Add Collaborators

1. Go to: Settings → Collaborators and teams
2. Add team members:
   - **Admin access:** Project lead, Technical lead
   - **Write access:** Content editors, Ministry directors
   - **Read access:** Pastors, Stakeholders

### Configure GitHub Issues (Optional)

Enable issues for tracking:
1. Settings → Features → Check "Issues"
2. Create issue templates:
   - Bug report
   - Content update request
   - Feature request

## Recommended GitHub Workflow

### For Content Updates

1. **Create a branch:**
   ```bash
   git checkout -b update/add-form-urls
   ```

2. **Make changes:**
   - Edit `data/rp-pathway-waypoints.json`
   - Update documentation if needed

3. **Commit changes:**
   ```bash
   git add data/rp-pathway-waypoints.json
   git commit -m "Add ChMeetings form URLs to all tracks"
   ```

4. **Push branch:**
   ```bash
   git push origin update/add-form-urls
   ```

5. **Create Pull Request:**
   - Go to GitHub repository
   - Click "Compare & pull request"
   - Request review from another editor
   - Merge after approval

### For Plugin Releases

When generating a new plugin version:

1. **Update CHANGELOG.md** with version number and changes
2. **Commit and tag:**
   ```bash
   git add CHANGELOG.md
   git commit -m "Release v1.0.1: Updated form URLs"
   git tag -a v1.0.1 -m "Release v1.0.1"
   git push origin main --tags
   ```

3. **Create GitHub Release:**
   - Go to: Releases → Draft a new release
   - Choose tag: `v1.0.1`
   - Title: "v1.0.1 - Updated form URLs"
   - Description: Copy from CHANGELOG.md
   - Attach generated plugin ZIP file
   - Click "Publish release"

## File Size Considerations

### Current Repository Size
The map image (pathway-map.png) is approximately 500KB, which is fine for GitHub.

### If Image Becomes Too Large (>1MB)

Consider using **Git LFS** (Large File Storage):

```bash
# Install Git LFS
git lfs install

# Track PNG files
git lfs track "*.png"

# Commit the .gitattributes file
git add .gitattributes
git commit -m "Configure Git LFS for images"
```

## Security Notes

### DO NOT Commit:
- ❌ API keys or passwords
- ❌ ChMeetings admin credentials
- ❌ Personal email addresses (in commit messages)
- ❌ Production database credentials

### Sensitive Data:
If you need to share sensitive information:
1. Use a password manager (1Password, LastPass)
2. Share credentials via secure channel (not GitHub)
3. Document in README: "Contact [person] for credentials"

## Troubleshooting

### "Permission denied (publickey)"
Your SSH key isn't configured. Either:
- Use HTTPS URL instead: `https://github.com/redemptionpoint/rp-pathway.git`
- Or set up SSH keys: https://docs.github.com/en/authentication

### "Remote already exists"
You've already added the remote. Update it:
```bash
git remote set-url origin https://github.com/redemptionpoint/rp-pathway.git
```

### "Large file detected"
GitHub has a 100MB file size limit. If your map image is too large:
1. Optimize with TinyPNG: https://tinypng.com
2. Or use Git LFS (see above)

### "Permission denied" when pushing
Check if you have write access to the repository:
1. Ask repository owner to add you as collaborator
2. Or fork the repository and submit a pull request

## Next Steps After Setup

1. ✅ Add ChMeetings form URLs to JSON
2. ✅ Create issues for remaining tasks
3. ✅ Invite collaborators
4. ✅ Set up branch protection
5. ✅ Document the plugin generation workflow

## Getting Help

- **Git/GitHub questions:** https://docs.github.com
- **Repository access issues:** Contact repository owner
- **Workflow questions:** See CONTRIBUTING.md

---

**Ready to push your first commit? Let's go!** 🚀
