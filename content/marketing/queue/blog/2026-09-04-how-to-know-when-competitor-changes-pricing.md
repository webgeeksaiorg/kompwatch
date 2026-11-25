---
platform: blog
type: article
status: queued-no-creds
keywords: [how to know when competitor changes pricing, detect competitor pricing change, monitor competitor website, track competitor pricing automatically]
title: How to Know When a Competitor Changes Their Pricing (Without Checking Every Day)
slug: how-to-know-when-competitor-changes-pricing
word_count_target: 1100
---

# How to Know When a Competitor Changes Their Pricing (Without Checking Every Day)

I used to open six browser tabs every Monday morning. Each one was a competitor's pricing page. I'd scan them, look for anything different, close them, and hope I hadn't missed anything from the week before.

I missed a lot.

One competitor dropped their base plan by $20. I found out from a prospect two weeks later who used it in a negotiation. Another added an annual plan discount. I found out when I lost a deal to them.

The manual approach doesn't work. Here's what does.

## Why pricing pages change more than you think

SaaS companies adjust pricing constantly. Not always the numbers — sometimes the structure. A per-seat model becomes per-workspace. A single paid tier splits into three. An "enterprise" plan goes from "contact us" to an actual price.

Each of these is a signal. And most of them happen quietly. No press release. No tweet. Just a paragraph rewritten at 2am by someone who finally got sign-off after three months of internal debate.

If you're not watching, you won't know until a prospect tells you. Or worse, an AE brings stale data into a demo.

## The wrong way to monitor competitors

**Google Alerts** — good for brand mentions and PR. Terrible for website changes. It indexes content, it doesn't diff it. You'll get alerted when they're mentioned in a Forbes article. You won't get alerted when they rewrote their pricing page.

**Checking manually** — works until it doesn't. You'll check every Monday for three months, then life happens, and you go two weeks without looking. That's exactly when they'll change something.

**Signed up for their newsletter** — useful for feature announcements they want you to see. Not useful for the stuff they're changing quietly.

## What actually works

The core idea is simple: take a snapshot of a webpage, compare it to yesterday's snapshot, alert on differences. Every website monitoring tool does this at the HTML level.

The trick is *what* you monitor and *how* you filter the noise.

### Watch sections, not pages

A pricing page has a lot of content that changes constantly: testimonials rotate, blog previews update, footer dates tick over. If you watch the whole page, you'll get false alarms constantly.

Watch only the section that matters. On most SaaS pricing pages, there's a plan grid — a `<div>` or a `<section>` with the actual plan names, prices, and features listed. Find the CSS selector for that section and watch only that.

```
.pricing-plans
.plan-grid
[data-section="pricing"]
```

One specific selector = one-tenth the noise.

### Use AI to explain what changed

Raw HTML diffs are hard to read. A diff that shows `<span>$49</span>` changed to `<span>$39</span>` is obvious. But a diff where three paragraphs shifted around because a plan was renamed is a wall of red and green text.

If you can run a plain-language summary on what changed — "they removed the 10-seat cap from the Business plan and added a custom onboarding line item" — you'll actually act on it.

### Check more than the pricing page

The pricing page is obvious. But there are other pages worth watching:

- **/features** — where they list capabilities. Features appear here before they're marketed heavily.
- **/changelog** — not every company has one, but those that do are essentially announcing their roadmap to you.
- **/careers** — 4 enterprise sales hires = an enterprise push coming in 90 days.
- **/docs** (or specific doc pages) — API pricing, rate limits, usage policies. These change and have real implications for builders and power users.

### Set a reasonable cadence

For pricing pages specifically: daily checks are worth it. These pages don't change often, but when they do you want to know the same day, not at your next weekly review.

For features and blog: every few days is fine.

For careers: weekly is plenty.

## A setup that takes 20 minutes

Here's the specific flow I use with [KompWatch](https://kompwatch.com):

1. Add each competitor URL with the CSS selector for their pricing section
2. Set daily snapshots
3. Get a plain-English email when anything changes

That's it. No integrations required, no Slack bot, no dashboard to log into. The alert just shows up when something changes.

The first week I ran it, one of my main competitors added a "Starter" plan at $29/mo. I'd been recommending to prospects that their entry price was $79. That gap matters.

## FAQ

**Can I do this for free?**
You can cobble something together with free tools — a cron job, a Python diff script, a free email service. It'll take a few hours to set up and maintain. If your time is worth more than $49/mo, that calculation tips pretty fast.

**How do I find the right CSS selector?**
Right-click the section you want to monitor in Chrome, choose "Inspect," and look at the HTML. Usually you're looking for a class on the containing `<div>` — something like `.pricing-grid` or `#plans`. If it's not obvious, `document.querySelector('.pricing')` in the browser console will confirm whether a selector matches.

**What if the competitor uses a React SPA and the pricing is loaded dynamically?**
Good question. Standard HTTP-based scrapers miss content that's loaded client-side. You need a headless browser (Chromium) that actually renders the JavaScript before taking the snapshot. This is why basic website change tools often miss SaaS pricing pages — the content doesn't exist in the raw HTML.

**How often should I actually review competitor changes?**
Get the alerts in real time. Review them once a week with context. The alert tells you *what* changed. The weekly review is where you think about *why* and whether it changes anything for you.

---

Competitor pricing changes are rarely big news. They happen quietly, they matter a lot, and the teams that know about them first have an edge. Twenty minutes of setup will save you from finding out in a sales call.

[Start tracking competitors →](https://kompwatch.com)
