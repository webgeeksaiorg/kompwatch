---
platform: twitter
type: tweet
status: draft
keywords: [SPA scraping, competitor tracking, web scraping challenges]
---
Spent 3 weeks building the scraper. Works great on static sites.

Then a user pastes a React SPA. The snapshot comes back empty. HTML is just a div with a script tag.

Had to swap the whole engine to Playwright, run headless Chrome, wait for the JS to hydrate. 

Annoying to build. But now it handles basically anything. Shipping bugs in public 🤷
