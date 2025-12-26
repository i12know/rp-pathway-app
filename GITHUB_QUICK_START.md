# Quick Start: Create GitHub Repository

This guide walks you through creating the `rp-pathway` repository on https://github.com/i12know/

## Step 1: Extract the ZIP File

```bash
# Download the ZIP file from Claude
# Then extract it to your desired location

# On Mac/Linux:
unzip rp-pathway-github-ready-final.zip
cd rp-pathway-github-prep

# On Windows:
# Right-click > Extract All
# Then open Command Prompt or Git Bash in that folder
```

## Step 2: Create Repository on GitHub

### Option A: Using GitHub Web Interface (Easiest)

1. **Go to:** https://github.com/new
   - Or click the "+" in top right > "New repository"

2. **Repository Settings:**
   ```
   Owner: i12know
   Repository name: rp-pathway
   Description: Interactive discipleship pathway map for Redemption Point Church
   Visibility: ○ Public  ● Private (recommended for church project)
   
   ⚠️ IMPORTANT: Leave these UNCHECKED:
   ☐ Add a README file
   ☐ Add .gitignore
   ☐ Choose a license
   
   (We already have these files!)
   ```

3. **Click:** "Create repository"

4. **You'll see a page with instructions** - ignore those, follow the steps below instead.

### Option B: Using GitHub CLI (If installed)

```bash
gh repo create i12know/rp-pathway \
  --private \
  --description "Interactive discipleship pathway map for Redemption Point Church"
```

## Step 3: Initialize Git and Push

Now that your repository exists on GitHub, let's push your files:

```bash
# Make sure you're in the rp-pathway-github-prep directory
cd rp-pathway-github-prep

# Initialize Git
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: RP Pathway MVP documentation and data"

# Rename branch to 'main' (GitHub's default)
git branch -M main

# Add your GitHub repository as remote
git remote add origin https://github.com/i12know/rp-pathway.git

# Push to GitHub
git push -u origin main
```

### If Using SSH (Recommended for long-term)

```bash
# Use this remote URL instead:
git remote add origin git@github.com:i12know/rp-pathway.git

# Then push:
git push -u origin main
```

## Step 4: Verify Upload

1. **Visit:** https://github.com/i12know/rp-pathway

2. **Check that you see:**
   - ✅ README.md displaying on homepage
   - ✅ Folders: docs/, data/, assets/, src/, releases/, chmeetings-config/
   - ✅ Files: CONTRIBUTING.md, CHANGELOG.md, etc.
   - ✅ Map image visible in assets/

3. **Click around:**
   - Open `docs/` folder - should see all documentation
   - Open `data/rp-pathway-waypoints.json` - should display in GitHub
   - Check that `.gitignore` is working (no ZIP files visible)

## Step 5: Post-Setup Configuration

### Set Default Branch Protection (Recommended)

1. **Go to:** Settings → Branches
2. **Add rule** for `main`:
   - ✅ Require pull request before merging
   - ✅ Require approvals (1+)
   - ✅ Dismiss stale reviews when new commits are pushed

### Add Collaborators

1. **Go to:** Settings → Collaborators
2. **Add people:**
   - Project leads (Admin)
   - Content editors (Write)
   - Stakeholders (Read)

### Add Repository Description & Topics

1. **Click:** ⚙️ gear icon (top right, near About)
2. **Description:** "Interactive discipleship pathway map for Redemption Point Church"
3. **Topics:** Add tags like:
   - `discipleship`
   - `church-management`
   - `wordpress-plugin`
   - `pathway`

## Troubleshooting

### "Permission denied (publickey)"

Your SSH key isn't set up. Either:

**Option 1: Use HTTPS instead**
```bash
git remote set-url origin https://github.com/i12know/rp-pathway.git
git push -u origin main
```

**Option 2: Set up SSH keys**
Follow: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

### "Remote already exists"

```bash
# Remove and re-add:
git remote remove origin
git remote add origin https://github.com/i12know/rp-pathway.git
git push -u origin main
```

### "Authentication failed" (HTTPS)

GitHub no longer accepts password authentication. Use:

**Option 1: Personal Access Token**
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use token as password when prompted

**Option 2: GitHub CLI**
```bash
gh auth login
# Follow prompts
```

### Files missing after push

```bash
# Check what was committed:
git status
git log --stat

# If files are missing, they might be in .gitignore
# Check .gitignore file
```

## Next Steps After Upload

### Immediate (First Hour)

- [ ] **Add collaborators** with appropriate permissions
- [ ] **Enable branch protection** on main
- [ ] **Create first issue:** "Add ChMeetings form URLs to JSON"
- [ ] **Pin repository** (optional - makes it show at top of your profile)

### Short Term (First Week)

- [ ] **Review all documentation** to ensure it's accurate
- [ ] **Create project board** (optional - for tracking tasks)
- [ ] **Set up ChMeetings** following `chmeetings-config/CONFIGURATION_REFERENCE.md`
- [ ] **Take screenshots** and update configuration journal

### Medium Term (First Month)

- [ ] **Generate WordPress plugin** using Builder
- [ ] **Add plugin to src/generated/**
- [ ] **Create first release** (v1.0.0)
- [ ] **Deploy to staging** WordPress site

## Useful Commands Reference

```bash
# Check repository status
git status

# See commit history
git log --oneline

# See what will be pushed
git diff origin/main

# Pull latest changes (after collaborators make changes)
git pull origin main

# Create a new branch
git checkout -b feature/my-changes

# Push branch to GitHub
git push origin feature/my-changes
```

## Repository URLs

After setup, you'll have:

- **Repository:** https://github.com/i12know/rp-pathway
- **Clone URL (HTTPS):** https://github.com/i12know/rp-pathway.git
- **Clone URL (SSH):** git@github.com:i12know/rp-pathway.git
- **Issues:** https://github.com/i12know/rp-pathway/issues
- **Releases:** https://github.com/i12know/rp-pathway/releases

## Getting Help

- **GitHub Docs:** https://docs.github.com/en/get-started
- **Git Basics:** https://git-scm.com/book/en/v2/Getting-Started-Git-Basics
- **Troubleshooting:** See main `SETUP.md` file in repository

---

**Ready?** Extract the ZIP and follow Step 2!

**Estimated Time:** 10-15 minutes
