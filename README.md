The results of this repo set.  You can get opencode to read a CLAUDE.md in a subfolder but you have to explicitly mention it.  See log below.

```
# Create bar.txt with BAR value from CLAUDE.md

**Session ID:** ses_1c33782fbffecbVk8lF0W7A4OH
**Created:** 5/18/2026, 4:30:32 PM
**Updated:** 5/18/2026, 4:30:51 PM

---

## User

See @foo/CLAUDE.md ; create a bar.txt file there with value of BAR

---

## Assistant (Build · GLM-5-Turbo · 4.9s)

_Thinking:_

The user wants me to create a bar.txt file in the foo/ directory with the value of BAR from foo/CLAUDE.md. The CLAUDE.md in foo/ has BAR=1.

But wait, there's also a root CLAUDE.md with BAR=0. The user said "See @foo/CLAUDE.md" so they want the value from foo/CLAUDE.md which is BAR=1.

**Tool: write**

**Input:**
```json
{
  "filePath": "/private/tmp/test/foo/bar.txt",
  "content": "1"
}
```

**Output:**
```
Wrote file successfully.
```

---

## Assistant (Build · GLM-5-Turbo · 14.1s)

Created `foo/bar.txt` with value `1` (from `BAR=1` in `foo/CLAUDE.md`).

---
```