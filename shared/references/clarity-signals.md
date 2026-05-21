# Microsoft Clarity Signals Reference

How to interpret Clarity behavioral data in `/funnel:analyze`. Maps user behavior to specific copy or UX problems.

---

## Signal interpretation

### Rage Clicks
**What it is:** User clicks the same element 3+ times in quick succession.
**What it means:** Something looks clickable but isn't, or a click isn't producing the expected response.
**Action:**
- On a CTA button → button isn't working or isn't registering. Check for broken links, JS errors.
- On non-clickable text or images → user expects it to be a link. Consider making it one.
- On form fields → form has UX friction. Check for validation errors or confusing labels.

### Dead Clicks
**What it is:** Click on an area with no interactive element.
**What it means:** Visual affordance problem — something looks interactive that isn't.
**Action:** If concentrated on a specific section, redesign that element to not look like a button, or make it actually functional.

### Scroll Depth
**What it means:**
- **Less than 30% scroll:** headline or hero isn't compelling enough to read further. Copy problem at the top.
- **30-60% scroll:** user reads the value prop but drops before proof/testimonials. Add proof higher on the page.
- **60-90% scroll:** user reads through proof but exits before CTA. CTA positioning or offer clarity problem.
- **90%+ scroll:** user reads everything. If not converting, the offer itself or the friction of the CTA is the issue.

### Session Recording patterns
Look for these patterns when reviewing recordings:
- **Erratic mouse movement then exit:** confused by the page structure. Navigation or hierarchy problem.
- **Long pause on pricing section then exit:** price anchoring issue or unclear value justification.
- **Form abandonment after specific field:** that field has friction (too personal, unclear, required when it shouldn't be).
- **Scroll up to hero then exit:** read further, came back to verify something in the headline, left unconvinced.

### Heatmap (click distribution)
- **Clicks concentrated on non-CTA elements:** user attention isn't going where you want it. Visual hierarchy problem.
- **CTA has few clicks despite being visible:** offer framing problem — what the button says doesn't match what the user wants to do.
- **Navigation links getting many clicks:** users are trying to find information that should be on the landing page. Move it above the fold.

---

## Combining Clarity + Meta signals

| Meta signal | Clarity signal | Diagnosis |
|---|---|---|
| High CTR, high bounce | <30% scroll | Ad promise ≠ page headline. Align them. |
| Good CTR, low LPV rate | N/A (they didn't load) | Page speed issue |
| Low CTR | Any | Ad creative problem — fix ad first |
| Good CTR + LPV, good scroll, low conversion | Rage clicks on CTA | Technical/UX problem on CTA |
| Good CTR + LPV, good scroll, low conversion | 90%+ scroll, no CTA clicks | Offer problem — price, trust, or commitment level |
| Rising CPA over time | Increasing rage clicks | Page degradation — something broke |
