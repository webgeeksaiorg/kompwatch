---
platform: reddit
type: comment
target: r/SaaS
status: draft
keywords: [track competitor pricing, manual monitoring, automation]
score: 8/10
---
I used to do this manually every Monday. Six pinned tabs, quick scan, screenshot anything that looked different, Slack message to the team. Took about 45 minutes and I still missed half the changes because I was going from memory.

The problem with manual checking is there's no diff. You're eyeballing. When a competitor quietly drops their starter plan from $79 to $59, your eye doesn't catch it on a quick scan — you'd have to actually remember what it was last week.

What worked better for me was picking the 4–5 pages that actually matter (pricing, /features, homepage hero, careers) and automating the detection piece. Even a simple cron job that diffs HTML and emails you is way better than the manual tab shuffle.

The analysis still needs humans. The detection doesn't.
