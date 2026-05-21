---
name: copy-variants
description: Generate A/B copy variants for a funnel bottleneck using proven copywriting frameworks
argument-hint: "bottleneck number from /funnel:analyze (e.g. '1'), or a URL + section description"
---

# Copy Variants Skill

Takes a diagnosed bottleneck and generates 3 ready-to-test copy variants using different frameworks. Each variant targets the same problem from a different psychological angle.

## Quick Start

- `/funnel:copy-variants 1` — generate variants for bottleneck #1 from the last analysis
- `/funnel:copy-variants https://yourpage.com hero` — generate variants for the hero section of a specific page

---

## Workflow

### Step 0: Get the bottleneck and current copy

**If `$ARGUMENTS` is a number:** retrieve bottleneck #N from the most recent `/funnel:analyze` output in this session. If no analysis exists, run `/funnel:analyze` first.

**If `$ARGUMENTS` is a URL + section:** fetch the page content from the URL, extract the specified section's copy. Ask the user to describe the problem if it's not obvious from the data.

**If no arguments:** ask which bottleneck or section to work on.

Once the bottleneck is identified, ask the user to paste the current copy for that section if it wasn't fetched from the URL.

### Step 1: Select the right frameworks

Based on the bottleneck diagnosis, select the most appropriate frameworks from `shared/references/copywriting-frameworks.md`:

| Bottleneck type | Best framework |
|---|---|
| Low CTR (ad not stopping the scroll) | AIDA |
| High scroll depth, low conversion (reading but not buying) | PAS or 4Ps |
| Good CTR but bounce after hero (promise ≠ page) | Before/After/Bridge |
| Exit at proof section | Before/After/Bridge |
| Exit at CTA (read everything, didn't act) | 4Ps |

Generate one variant per framework. Label each clearly.

### Step 2: Generate the variants

For each variant:

1. **Read the current copy** — what's the existing angle? What's it saying?
2. **Apply the framework** — rewrite it following the framework's structure from `shared/references/copywriting-frameworks.md`
3. **Apply the writing rules** — these apply to ALL variants:
   - Sentences under 20 words
   - No em dashes — use commas, colons, or periods
   - No preamble clauses ("Leveraging X, we..." → just start with the verb)
   - No stacked adjectives — pick one
   - No filler: "world-class", "cutting-edge", "innovative", "seamless"
   - Each bullet or sentence carries one idea
   - Every claim that can be quantified must be quantified
4. **Self-critique before presenting** — re-read each variant. If any sentence sounds like AI wrote it, rewrite it. If any claim is vague, make it specific.

### Step 3: Output the variants

Format:

```
## Copy Variants — [Section name] — targeting [bottleneck description]

### Current copy
[Paste of the existing copy]

**What's not working:** [One sentence diagnosis from the data]

---

### Variant A — AIDA
[Full copy for this section, written in AIDA structure]

**Why this angle:** [One sentence on what psychological lever it pulls]

---

### Variant B — Problem-Agitate-Solution
[Full copy]

**Why this angle:** [One sentence]

---

### Variant C — Before / After / Bridge
[Full copy]

**Why this angle:** [One sentence]

---

### How to deploy these variants

**Option 1 — Manual:** Copy the variant you want to test, update your landing page, and run `/funnel:ab-setup` to structure the test.

**Option 2 — Generate a new landing page:** Say "generate a full landing page using Variant B" and I'll produce an HTML file you can upload to your host.

**Option 3 — Auto-upload via FTP:** If FTP is configured in your `.env`, say "upload Variant B via FTP" and I'll generate and deploy the page automatically.

**Option 4 — Meta ad copy:** If this is for an ad rather than a landing page, say "create a Meta campaign with Variant A" and I'll use the Meta API/MCP to create the campaign draft.
```

### Step 4: Generate full page or deploy (if requested)

**If the user requests a new landing page:**
Generate a complete, production-ready HTML file based on the chosen variant:
- Clean semantic HTML5
- Inline CSS for portability (no external dependencies)
- Mobile-responsive layout
- CTA button with the action the user specifies
- Structured for fast load (no JS unless the user requests it)
- Save as `landing-[variant]-[date].html` in the current directory

**If FTP is configured and user requests auto-upload:**
Check that `FTP_HOST`, `FTP_USER`, `FTP_PASSWORD`, and `FTP_REMOTE_PATH` are all set.
Use Bash to upload:
```bash
curl -T landing-variant-b-[date].html \
  --user "$FTP_USER:$FTP_PASSWORD" \
  "ftp://$FTP_HOST$FTP_REMOTE_PATH/landing-variant-b-[date].html" \
  --ftp-create-dirs
```
Confirm the upload succeeded and provide the public URL if derivable from `FTP_HOST` + `FTP_REMOTE_PATH`.

**If Meta MCP/API is available and user requests a campaign:**
Create a draft campaign with the variant copy. Confirm all parameters with the user before submitting:
- Campaign name
- Ad set targeting (audience)
- Budget
- Creative copy from the chosen variant
Do NOT submit without explicit user confirmation.
