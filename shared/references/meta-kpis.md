# Meta Ads KPI Reference

What each metric signals and what action it implies. Use this in `/funnel:analyze` to diagnose bottlenecks.

---

## The funnel interpretation model

```
Impressions → Reach → CTR → Landing Page Views → Conversions
     ↑              ↑             ↑                    ↑
  Audience      Creative      Copy/Hook           Page + Offer
  problem       problem       problem              problem
```

---

## Metrics and what they mean

### CTR (Click-Through Rate)
- **Benchmark:** 1-3% for cold audiences; 3-5%+ for warm/retargeting
- **Below benchmark → creative or hook problem.** The ad is reaching people but not stopping the scroll. Test new headlines and first 3 seconds of video.
- **Above benchmark but low conversions → landing page or offer problem.** The hook works but the promise isn't fulfilled on the page.

### CPM (Cost per 1,000 Impressions)
- **High CPM (>$20 for broad audiences):** audience is too narrow or too competitive. Widen targeting or shift to a less-contested placement.
- **Rising CPM trend:** creative fatigue. Frequency is climbing, audience has seen it. Refresh creative.

### Frequency
- **Above 3:** creative fatigue territory. Same audience seeing the same ad too many times. Introduce new creative or expand audience.
- **Above 5 with no conversion lift:** pause the ad set and rebuild with fresh creative.

### ROAS (Return on Ad Spend)
- **Below 1:** spending more than earning. Stop and diagnose before scaling.
- **1-2:** marginal. Check if post-purchase LTV justifies it (subscription, repeat purchase).
- **3+:** healthy. Test scaling budget 20% every 3 days.
- **Sudden drop with unchanged creative:** check for iOS attribution loss, seasonal shifts, or landing page breakage.

### Cost Per Conversion / CPA
- Compare to average order value (AOV) or lead value. If CPA > AOV, the economics don't work.
- Rising CPA with stable ROAS: check if AOV is dropping (smaller orders, fewer upsells).

### Hook Rate (3-second video views / Impressions)
- **Below 25%:** hook isn't working. First frame problem — test a different opening visual or text overlay.
- **Above 25% but low CTR:** hook works but the body doesn't deliver. Rewrite the middle of the ad.

### Landing Page View Rate (Landing Page Views / Link Clicks)
- **Below 60%:** page is loading slowly. Check Core Web Vitals. Every second of load time costs ~7% conversion rate.
- **60-80%:** acceptable. Some drop-off is normal (wrong clicks, accidental clicks).

---

## Diagnosis flowchart

```
Low conversions overall
├── CTR low → creative/hook problem → test new ad creative
├── CTR good, LPV rate low → page load speed → optimize performance
├── CTR good, LPV good, bounce high → landing page copy/offer mismatch
│   └── Run Clarity analysis to see where they exit
└── Everything looks good → attribution problem (iOS, pixel, conversion event)
    └── Check Meta Events Manager for signal quality score
```
