---
platform: blog
type: article
status: ready
keywords: [how to track competitor pricing changes, track competitor website changes automatically, competitor price monitoring, Crayon alternative]
---

# How to Track Competitor Pricing Changes Automatically (Without Paying $500/mo)

I used to have six browser tabs pinned. Every Monday morning, I'd click through each one — checking for pricing page changes, feature tweaks, any sign that a competitor had moved. Half the time I'd forget to check. The other half, I'd miss changes that happened on a Wednesday.

This is a solvable problem. And you don't need Crayon to solve it.

Here's exactly how to track competitor pricing changes automatically, from the most basic setup to something more robust.

---

## Why pricing pages are the highest-value thing to monitor

Your competitor's pricing page is a direct signal of their strategy. When they:

- Remove a free tier → they're going upmarket
- Add "Contact Sales" to a plan → enterprise pivot in progress
- Drop a price point → responding to market pressure (or you)
- Add a new tier → found a new segment worth serving

None of this shows up in press releases. It just quietly appears on a page. And if you find out 48 hours later during a sales call, you've already lost that moment.

Pricing changes also happen more than you'd think. I monitored 40+ SaaS competitors for a year — about 42% of them made at least one material pricing change per quarter. That's not rare. That's routine.

---

## Option 1: Google Alerts (free, mostly useless for this)

Google Alerts watches the web index for mentions of a keyword. It does not watch an actual webpage.

That means: competitor changes their pricing page? Google Alerts probably won't catch it. No new article was published. No new page was indexed. The HTML just changed.

Google Alerts is fine for press mentions and news. For pricing page changes, it's nearly useless. Skip it.

---

## Option 2: Visualping or similar (free tier, manual)

Visualping lets you paste a URL, highlight a region of the page, and get an email when it changes. The free tier limits you to a small number of checks per day at infrequent intervals.

This works. For 1–2 competitors and low urgency, it's fine.

The problems at scale:
- Free tier checks every 24 hours at best
- Highlighting the right region is tedious and breaks when the page layout changes
- No diff summary — you get a screenshot, you figure out what changed
- No classification (pricing change? feature change? copy tweak?)

For a small team monitoring 5+ competitors, this gets unwieldy fast.

---

## Option 3: Build a scraper (free, takes a weekend)

This is what I did before turning it into a product. The basic setup:

1. Playwright (or Puppeteer) to render JavaScript-heavy pages
2. Store the HTML snapshot to a database or S3
3. Diff against the previous snapshot
4. Email yourself when something changes

The tricky parts no one warns you about:

**SPAs.** Single-page apps load content dynamically. `curl` just gets you the shell. You need a real browser. Playwright handles this — but you need to know to use it.

**What counts as a "change."** Every pricing page has timestamps, session tokens, or dynamic ad slots that change on every load. You need to strip those before diffing or you'll get a thousand false positives. I still tweak my ignore rules regularly.

**Pricing toggle states.** A lot of SaaS pricing pages have a monthly/annual toggle. The URL doesn't change. You have to click the toggle, capture the state, and diff both versions. Fun to implement once, annoying to maintain.

If you're technical and want full control, this approach is worth the weekend. Code is straightforward, hosting is cheap (a small VPS or cron job on Railway works fine).

---

## Option 4: Use a monitoring tool built for this

If you'd rather not maintain a scraper, there are a few options at different price points.

**Free tier:** KompWatch (I built it — obvious disclosure) has a free tier that monitors up to 3 URLs with daily snapshots and email alerts. Good for founder-stage monitoring.

**$49/mo (Pro):** KompWatch Pro covers up to 25 competitors with hourly checks, AI-generated summaries of what changed and why it matters, severity classification, and a weekly digest. This is the tier most 5–20 person SaaS teams use.

**$500–$25K/year (Enterprise):** Crayon, Klue, Kompyte. Full competitive intelligence platforms with battlecard generators, Slack integrations, analyst workflows, social listening, patent tracking. Genuinely powerful. Genuinely overkill for teams without a dedicated CI analyst.

The honest breakdown: if you're a team of 1–10, you probably need the $49 option. If you're a sales-led organization with 50+ reps and a CI program, the enterprise tools are worth it.

---

## What to actually monitor (not just pricing)

While you're setting this up, here's the full list of pages worth tracking per competitor:

1. **/pricing** — the obvious one; track all toggle states
2. **/features** or **/product** — where they bury new capabilities in footnotes
3. **/jobs** — 4 ML engineer postings in one week = 6-month roadmap signal
4. **The page ranking #1 for your primary keyword** — their current messaging bet
5. **Case studies or /customers** — who they're targeting, which verticals they're winning

Skip the homepage. It changes constantly and mostly signals nothing strategically meaningful.

---

## The workflow that actually sticks

Monitoring is worthless without a response workflow. Here's mine:

1. Alert fires → AI summary says "pricing: removed $29 starter tier, annual only now"
2. I check the diff — confirm it's real, not a flicker
3. I update our battlecard with the new info
4. If it's a material change (pricing tier killed, free tier removed), I flag it for the next team sync

Takes 5 minutes. That's the whole thing. No weekly review meetings. No 30-slide CI decks.

The mistake most teams make is trying to build a comprehensive CI program before they have the basics. Start with pricing pages on 3–5 key competitors. Get alerts working. Then expand.

---

## FAQ

**How often should you check competitor pricing pages?**
Daily is fine for most teams. Hourly if you're in a hyper-competitive space where pricing moves fast. Weekly is probably too slow — a lot can change in 7 days.

**Can you track SaaS pricing pages with JavaScript toggles?**
Yes, but you need a headless browser (Playwright/Puppeteer), not a plain HTTP request. The toggle state has to be interacted with programmatically. Most simple monitoring tools don't handle this — it's one of the things KompWatch specifically built for.

**Is it legal to scrape competitor pricing pages?**
Pricing pages are publicly accessible information. Courts have generally held that scraping publicly available data is legal (see hiQ vs LinkedIn). That said, check terms of service and don't hammer servers. Reasonable scraping frequency (once per hour max) is universally fine.

**What's the cheapest way to get started?**
Free tier of a tool like KompWatch, or build a simple Playwright script + cron job + email via Resend or Postmark. The DIY route costs maybe $5/month in hosting if you already know the tech.

**Do I need to monitor all competitors equally?**
No. I monitor 3 competitors intensely (daily, multiple pages each) and 8–10 others at low frequency (weekly, pricing page only). Focus your budget and attention on the ones you actually lose deals to.

---

The goal is simple: know before the sales call. Everything else is optimization.
