---
platform: twitter
type: tweet
status: queued-vault-down
keywords: [competitor website monitoring, SPA scraping, website change detection]
---
3 weeks building the scraper. Works great on static sites.

Then someone adds a competitor that runs on React with lazy-loaded pricing. Tool returns blank HTML. Great.

SPAs are genuinely annoying to monitor. You need a real browser — not just an HTTP client. That's why we use Playwright under the hood. Slower, more infrastructure, but actually works.

Still breaks on some edge cases. Fixing them one by one.
