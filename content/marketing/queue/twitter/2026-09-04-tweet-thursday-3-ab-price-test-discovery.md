---
platform: twitter
type: tweet
status: ready
keywords: [SaaS competitor monitoring, website change detection, builder story]
---
3 weeks debugging why the scraper kept missing a competitor's pricing change.

Turned out they A/B tested two different pricing pages at the same URL. Random 50/50 split. Some snapshots hit $79/mo, some hit $99/mo.

The scraper wasn't broken. The competitor was running a live price test on their own users.

Wild thing to accidentally discover.
