# WINDOWS USERS - READ ME FIRST!

## Quick Fix for Garbled Characters in Notepad++

If you see strange characters like this when opening .md files:
```
â"Œâ"€â"€â"€â"€ or â"‚ or â"
```

**Here's the fix:**

### Option 1: Change Encoding in Notepad++ (Recommended)

1. Open the .md file in Notepad++
2. Click: **Encoding** menu (top menu bar)
3. Select: **Encoding in UTF-8** (NOT "UTF-8-BOM")
4. The file should now display correctly!

Do this for each .md file you open.

### Option 2: Set Default Encoding

1. In Notepad++: **Settings** → **Preferences**
2. Click: **New Document** tab
3. Set **Encoding:** to `UTF-8`
4. Click **OK**
5. Close and reopen files

### Option 3: Use a Different Editor

These editors handle UTF-8 automatically:
- **VS Code** (recommended) - https://code.visualstudio.com/
- **Sublime Text** - https://www.sublimetext.com/
- **Atom** - https://atom.io/
- **GitHub Desktop** (has built-in editor)

### Option 4: View on GitHub

Once you upload to GitHub, view the files there - they display perfectly in the web interface!

## What's Happening?

The .md files use UTF-8 encoding (standard for modern files). Some of the diagrams use box-drawing characters that look like:

```
+------------------+
|   VISITOR        |
+------------------+
        |
        v
```

These are actually fancy Unicode characters that draw nicer boxes. Windows Notepad++ sometimes doesn't auto-detect UTF-8.

## Files Most Affected

These files have ASCII diagrams:
- `docs/prd-part2-system-architecture.md`
- `docs/source-code-structure.md`
- `chmeetings-config/CONFIGURATION_JOURNAL.md`
- `README.md`
- `SUMMARY.md`

## Still Having Issues?

The content is still readable even with garbled box characters - they're just decorative diagrams. The important text and instructions are all in plain English!

---

**TL;DR:** In Notepad++, click **Encoding → Encoding in UTF-8**

Or just use VS Code, which is free and handles this automatically! 😊
