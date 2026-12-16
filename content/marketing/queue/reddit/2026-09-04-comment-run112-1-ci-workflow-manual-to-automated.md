---
platform: reddit
type: comment
target: r/SaaS — thread asking how founders track competitors
status: queued-vault-down
keywords: [track competitors SaaS, competitor monitoring workflow, affordable competitive intelligence]
---
I went through several iterations of this before landing on something that stuck.

First was just bookmarking tabs and checking them manually every Monday. That worked fine until it didn't — missed a competitor dropping their price on a Wednesday, found out from a prospect on Friday.

Then tried Google Alerts. Better for press coverage, useless for website changes. It doesn't alert you when someone rewrites their pricing page.

Eventually built something myself: a cron job that screenshots key competitor pages, diffs them, and emails me a plain-English summary. The pages I track: pricing, features/comparison, homepage headline, and careers (job postings are an underrated signal — 3 ML engineer listings usually means they're building something).

The main thing I learned: be specific about what you're watching. "Track competitor website" is too broad. "Alert me when the word 'enterprise' appears on their pricing page" — that's actionable.

If anyone's doing this manually and wants to automate it, happy to share the approach.
