---
platform: twitter
type: reply
target: threads about building in public, indie hackers, solo founders
status: draft
keywords: [indie founder SaaS, building in public, bootstrapped SaaS]
---
The scraper was the hardest part. Playwright handles it fine for most sites, but SPAs that lazy-load content still trip it up maybe 15% of the time.

We wait for network idle, give it an extra 2s buffer, still misses things occasionally.

Worth it though — the alternative was building an API-based approach and then half your competitors' pricing pages aren't accessible via API anyway.
