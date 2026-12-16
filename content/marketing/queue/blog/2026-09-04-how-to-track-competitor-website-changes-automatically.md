---
platform: blog
type: article
status: queued-vault-down
keywords: [how to track competitor website changes, monitor competitor pricing page, competitor website monitoring tool, detect when competitor changes website]
title: "How to Know When a Competitor Changes Their Website (Without Checking Manually)"
description: "A practical guide to setting up competitor website monitoring — from free DIY setups to automated alerts — so you stop finding out about price changes from your prospects."
---

# How to Know When a Competitor Changes Their Website (Without Checking Manually)

For 18 months I checked competitor websites every Monday morning. Six browser tabs, a spreadsheet, 45 minutes I never got back.

Then I missed a pricing change. It happened on a Wednesday. I found out from a prospect who brought it up mid-demo. That's the worst way to get competitive intel.

Here's what I learned about tracking competitor website changes — and how to actually do it without spending your Monday mornings on it.

---

## Why Manual Competitor Monitoring Breaks Down

The obvious problem: you check on a schedule. Competitors don't change on a schedule.

The less obvious problem: you get fatigued. If nothing changes for three weeks, you start skimming. By week five you're not really looking — you're just going through the motions.

The invisible problem: you're only checking the pages you think matter. But a competitor quietly adding "SSO" to their feature comparison table is a bigger signal than a homepage redesign, and you'd probably miss it.

Manual monitoring works until the moment it doesn't. The gap between "nothing changed for weeks" and "they just dropped their price by 30% and I don't know" is entirely invisible to you.

---

## What to Actually Monitor

Not everything. This is where most people go wrong — they try to track everything and end up tracking nothing.

Four pages matter:

**1. Pricing page**  
The obvious one. Watch for tier changes, number changes, and especially copy changes. A competitor switching from "per seat" to "per workspace" pricing is a strategy shift, not just a UI update. It tells you something about how they think their product creates value.

**2. Features / comparison page**  
These are updated manually, which means changes are intentional. When a row appears that wasn't there before — API access, SSO, audit logs — something shipped or is about to. I've had customers catch competitor launches this way 2-3 weeks before the press release.

**3. Homepage headline**  
This is the most-tested page on any SaaS site. When a competitor rewrites their headline, they're usually responding to something: a customer insight, a lost deal pattern, a new positioning thesis. It's one of the most useful signals that often gets ignored.

**4. Careers page**  
Underrated. Completely underrated. Three ML engineer job listings where there were none last month? They're building something. A sudden cluster of enterprise sales hires? They're moving upmarket. You can often read a competitor's 6-month roadmap from their hiring patterns.

That's it. Four pages. Don't start with 20.

---

## The Free DIY Setup

If you want to start without paying for anything, here's what actually works:

**Google Alerts — good for news, bad for website changes**  
Google Alerts notifies you when a URL is indexed — not when the page content changes. It's good for press coverage and blog posts. It won't tell you when someone rewrites their pricing page. Know the difference before you rely on it.

**VisualPing / Distill.io — decent for simple pages**  
Both of these let you watch a URL and alert you when content changes. Free tiers exist. They work reasonably well for static pages. The gap: they struggle with JavaScript-heavy sites. If your competitor's pricing page is a React SPA, these tools often return no content to compare.

**Manual + calendar reminder**  
Honestly this beats nothing. Set a recurring Thursday calendar event (Thursday is statistically when SaaS companies publish changes — something about wanting to avoid Monday morning bugs and wanting to capture Friday news cycles). 20 minutes, four pages, notes in a shared doc.

The problem with all of these: you still have to do something with the information. The alert fires, you click the link, you stare at a diff of HTML, and you try to figure out what changed and why. That translation from "something changed" to "here's what this means for how we position and sell" is where most teams get stuck.

---

## What Automated Monitoring Looks Like

The setup that actually replaced my Monday ritual:

A script runs every 8 hours. It opens each competitor's URL with a real browser (HTTP clients return blank HTML on SPAs — you need Playwright or Puppeteer to actually render the page). It takes a screenshot and captures the text content.

It compares the current snapshot to the last one. If anything changed, it doesn't just fire a "something changed" alert — it passes the diff to an AI that summarizes it in plain English: "Competitor A added a new 'Teams' tier at $299/mo that includes SSO and audit logs. Their previous top tier was $149/mo."

That summary goes to a Slack channel or an email digest. The team reads it and decides if it's worth acting on.

The whole thing runs on its own. No Monday ritual.

The tricky part is the SPA problem. A lot of modern websites render content in JavaScript after the initial page load. A simple HTTP request to `competitor.com/pricing` returns a nearly empty HTML document. You need a headless browser that waits for the page to fully render before capturing anything. This is why tools like `curl` or basic scraping don't work for most SaaS pricing pages in 2026.

---

## The Signal Hierarchy

Not all changes are equal. Here's roughly how I think about urgency:

**High — act within 48 hours:**
- Pricing drop (especially if it crosses your price point)
- New tier that undercuts your positioning
- Enterprise plan added where there wasn't one

**Medium — discuss at next standup or weekly review:**
- Homepage headline rewrite
- New feature added to comparison table
- Careers page spike in a relevant function

**Low — log it, revisit quarterly:**
- Design changes
- Blog posts
- Case study additions

Most "competitor changed their website" alerts fall in the low category. The systems that filter by severity are the ones that people actually use.

---

## Common Mistakes

**Watching too many pages.** You'll get alert fatigue and start ignoring everything. Four pages per competitor, max.

**Alerting too aggressively.** If every small CSS change fires an alert, you'll train yourself to ignore them. Filter for meaningful content changes.

**Not having a process for acting on the intel.** The best monitoring setup in the world is useless if the alert lands in an inbox nobody reads. The output has to go somewhere with a known owner: a Slack channel, a weekly brief, a sales prep doc.

**Treating competitor changes as a threat instead of a signal.** A competitor dropping their price by 20% doesn't mean you have to match it. It might mean they're struggling with conversion. A competitor adding enterprise features might mean they're abandoning your shared market, not attacking you.

---

## FAQ

**How often should I check competitor websites?**  
Daily is overkill for most changes. Twice a week catches most pricing and feature updates within a reasonable window. Weekly is the minimum if you're in a fast-moving market.

**What if competitor pages are JavaScript-heavy?**  
You need a headless browser (Playwright, Puppeteer). Simple HTTP requests won't work. This is the main reason DIY setups fail on modern SaaS sites.

**Is it ethical to monitor competitor websites?**  
Yes. You're observing public information, the same way a customer or journalist would. You're not bypassing auth, scraping private data, or violating terms of service by visiting public pages.

**What's the cheapest way to start?**  
Distill.io free tier for simple pages. Manual review with a calendar reminder for SPA-heavy sites. Upgrade to automation when manual monitoring misses something important — that's usually the trigger.

---

The Monday tab ritual served me for a while. It just had an expiration date I didn't know about. The first time a competitor makes a move you should have seen coming, you'll want something better in place.

That's what KompWatch does — monitors competitor websites automatically and summarizes changes in plain English. It's $49/mo and takes about 10 minutes to set up. Worth trying if you're currently doing this by hand.
