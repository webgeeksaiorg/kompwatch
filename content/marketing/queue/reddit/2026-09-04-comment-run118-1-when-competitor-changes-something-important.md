---
platform: reddit
type: comment
target: r/SaaS — threads asking "how do you know when a competitor changes something important"
status: queued-vault-down
keywords: [competitor monitoring SaaS, track competitor website changes, competitive intelligence small team]
---
We track this automatically now, but before that I had a 6-tab bookmark folder I'd open every Monday. Worked fine until it didn't — missed a competitor dropping their free tier mid-quarter, found out when a prospect mentioned it in a call.

After that I got more systematic. A few things that have been useful:

**Pages that actually matter (the rest is noise):**
- Pricing page (obviously)
- Their main features or product page
- Any /alternatives or /vs/ comparison pages they run — this tells you who they're scared of
- Job listings (engineering hires predict roadmap moves 2-3 months out)
- Careers page existence at all (if it disappears, something's wrong internally)

**Cadence:** Daily for pricing + features. Weekly glance at job listings.

**What counts as "important":** Pricing change, feature moving between tiers, "Contact Sales" replacing a price point, feature removal. Those all have direct sales impact. New blog post? Not important.

For tooling, I built KompWatch (shameless plug, it's free to start) because I got tired of doing this manually. Takes a headless browser screenshot daily and runs an AI diff to classify the change type. The classification is the useful part — "they removed the free tier" is actionable, "HTML changed at line 847" is not.

If you don't want to use a tool, the manual version still works fine at 3-4 competitors. Just be honest with yourself about whether you'll actually check it every week.
