---
platform: twitter
type: reply
target: threads asking "how do you know if a competitor change is actually important or just noise?"
status: draft
keywords: [competitor change severity, website monitoring alert fatigue, CI signal vs noise]
---
We built a 0–100 confidence score for every change we detect. CONTENT changes on a pricing page score high. A footer link swap scores low.

Honestly the classification problem is harder than the scraping. HTML changes constantly — navigation tests, analytics pixels, button color experiments.

The filter is: did something a human would care about change? Pricing tier? Feature name? A "Contact Sales" button that wasn't there yesterday?

That's the bar. Everything else is noise.
