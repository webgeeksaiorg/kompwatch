---
platform: blog
type: article
status: queued-no-creds
keywords: [how to monitor competitor pricing, track competitor pricing changes, competitor pricing alerts, competitor monitoring tool]
title: How to Monitor Competitor Pricing Changes (Without a $10K/Year Tool)
---

# How to Monitor Competitor Pricing Changes (Without a $10K/Year Tool)

Your competitor changed their pricing last Tuesday. Added a new enterprise tier. Quietly removed the feature that you were using as a differentiator in every sales call.

You found out from a prospect who mentioned it three weeks later.

That's the problem this article is about.

---

## Why pricing pages are the highest-signal page on any competitor's site

Most teams focus their competitive intelligence on features and marketing copy. That stuff matters. But pricing pages are where strategy becomes explicit.

When a competitor changes their pricing page, something real happened:

- They tested a price point and it worked (or didn't)
- They shifted upmarket and need enterprise ACVs to justify their cost base
- They killed a free tier because free users weren't converting
- They added a new plan to capture a segment they were losing

None of this gets announced in a press release. It just shows up on the page. And if you're not watching, you miss it.

---

## The manual approach (and why it fails)

The obvious answer is to check the page regularly. Most teams do this in one of two ways:

**Option 1: Browser tabs on Monday morning.** Somebody has competitor URLs bookmarked. They open them, scroll, compare to what they remember. Catch maybe 50% of changes. Miss the subtle ones — a price that went from $79 to $89, a feature that moved from Pro to Enterprise.

**Option 2: Google Alerts.** Set up alerts for the competitor's name. Works great for press coverage and blog posts. Catches exactly 0% of pricing page changes — because those pages aren't indexed as news.

The issue with both is the same: human memory is not a diff tool. You can't reliably spot what changed on a page you last looked at a week ago.

---

## What actually works: automated page monitoring

The correct approach is running a scraper on a schedule, storing the page state, and diffing new state against old.

Here's what that looks like practically:

1. **Scrape the page** — using a headless browser (not just HTTP requests — most modern pricing pages are JavaScript-rendered, so you need something like Playwright to get the full DOM)

2. **Store a snapshot** — save the full HTML or a targeted section (the pricing table specifically)

3. **Run a diff** — compare the new snapshot to the last one and identify what changed

4. **Classify the change** — did a price change? Did a feature move between tiers? Did a plan get added or removed?

5. **Alert with context** — don't send a raw HTML diff. Send a plain English summary: "Competitor X raised their Pro plan from $79 to $99 and moved SSO from Pro to Enterprise."

Steps 1–4 are purely mechanical. Step 5 is where AI actually adds value — summarizing what a diff means, not just what it shows.

---

## The pages to monitor (and the ones to skip)

Not all competitor pages are worth watching. This is the list that actually matters:

**Watch:**
- **Pricing page** — the whole point of this article
- **Features or product page** — positioning shifts here before they hit the blog or press
- **Careers/jobs page** — hiring patterns reveal roadmap. 4 ML engineers = AI feature coming. 6 enterprise AEs = upmarket push incoming
- **Alternatives or comparison page** — which competitors they're attacking tells you who they fear

**Don't bother:**
- **Homepage** — changes constantly, mostly A/B testing copy, rarely strategic signal
- **Blog** — RSS handles this better than a scraper
- **News/press page** — Google Alerts is better here

If you're monitoring 5 pages per competitor across 5 competitors, that's 25 pages. That's a reasonable weekly snapshot load. More than that and you need to start triaging by severity.

---

## The CSS selector trick

One thing that makes pricing page monitoring much more reliable: don't scrape the whole page, scrape the pricing table specifically.

Most pricing pages have a clear pricing table element. If you use a CSS selector like `.pricing-table` or `[data-testid="pricing"]` (or whatever matches that specific site), you ignore the navbar, footer, cookie banners, chat widgets, and every other dynamic element that changes constantly without being meaningful.

This reduces false-positive alerts by roughly 60-70% in my experience. When an alert fires, it's because the actual pricing content changed — not because the company updated their cookie consent banner.

---

## Severity classification

Not all pricing changes are equal. Here's how I think about it:

**High severity:**
- Price increases on any tier
- Features moved from lower to higher tier (capability restriction)
- Free tier removed or restricted
- "Contact Sales" appearing on what was previously a self-serve plan

**Medium severity:**
- New tier added
- Trial period changed (14 days → 7 days)
- Feature added to a plan
- Annual billing discount changed

**Low severity:**
- Copy changes on existing features ("unlimited" → "up to 10,000/month")
- UI restructuring with no actual feature/price changes
- New FAQ entry added

The reason severity matters is alert fatigue. If every change triggers the same loud notification, teams start ignoring the notifications. High-severity changes should interrupt. Low-severity changes should land in a weekly digest.

---

## Practical setup options

**DIY (cheapest, most work):** Set up a Playwright cron job, diff the HTML, email yourself the results. Free except your time. Gets painful at 10+ competitors.

**Visualping / ChangeTower:** Simple page monitoring, good for catching visual changes. No semantic classification — you get a screenshot diff, not a "this feature moved from Pro to Enterprise" summary. Good starting point.

**KompWatch ($49/mo):** This is my tool, so obvious disclosure. Headless Chromium snapshots, AI-generated plain English summaries, severity classification per change, weekly email digest. Built specifically for SaaS teams monitoring 5-15 competitors. Not for enterprise teams with dedicated CI analysts — that's what Klue and Crayon are for.

**Klue / Crayon ($10K+/year):** Full competitive intelligence platforms. Battlecard builders, Slack integrations, win/loss analysis. Genuinely powerful if you have a CI analyst and a sales team large enough to consume the output. Overkill for a 10-person startup.

---

## FAQ

**Can I use Google Alerts to monitor pricing pages?**

No. Google Alerts monitors the web index for new content mentioning keywords. Pricing page changes don't appear in the index as separate news items — they're changes to an existing page. Alerts won't catch them.

**How often should I scrape competitor pricing pages?**

Daily is the right interval for high-stakes competitors. Weekly is enough for lower-priority ones. More than once a day is overkill for most pricing pages — they change slowly.

**What if the pricing page is behind a login?**

That's a hard problem. Automated monitoring behind auth requires a valid session, which means account credentials and dealing with session expiration. For public pricing pages, this isn't an issue. For gated pricing (B2B enterprise tools that don't show pricing publicly), you're mostly stuck with manual checks or relying on community reports.

**Do I need a headless browser or will HTTP requests work?**

Depends on the competitor's stack. Many modern SaaS pricing pages are JavaScript-rendered — the HTML you get from a simple HTTP request is a nearly-empty shell, with the actual content injected client-side. If you open a competitor's pricing page and "view source" shows you the content, HTTP requests work. If view source shows a React mount point, you need a real browser.

**What's the most important thing to actually do with pricing change alerts?**

Update your battlecards and sales deck immediately. The 24-hour window after you spot a change is when you have information advantage. After that, your prospects will have heard about it too.

---

The gap isn't information — it's how fast you respond to it. That's what automated monitoring buys you: time.
