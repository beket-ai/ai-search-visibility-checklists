# Search Console + GA4 checklist for AI search traffic

Since December 1, 2026, Search Console's Generative AI performance report shows clicks, impressions and CTR from Google AI Overviews and AI Mode combined. Neither Search Console nor GA4 shows which searches triggered the AI answer, so pair the reports with manual checks.

## One-time setup: link Search Console to GA4

Requirements (from Google's help page):

- [ ] You have the **Editor** role on the GA4 property and are a verified owner of the Search Console property
- [ ] Both properties collect data for the same set of pages
- [ ] A web data stream links to only one Search Console property, and vice versa

Steps:

1. In GA4 **Admin**, under **Product links**, click **Search Console Links**.
2. Click **Link**.
3. In "Link to Search Console properties I manage", click **Choose accounts** and select your property.
4. Click **Confirm**, then **Next**.
5. Select your site's web data stream.
6. Click **Next**, review and submit.

Search Console data reaches GA4 about 48 hours after collection, and GA4 keeps at most 16 months of it. A link can't be edited; delete it and create a new one.

Also check:

- [ ] Search Console **Settings > Search generative AI** includes your site (excluding it means no traffic or impressions from these features)
- [ ] Key pages are indexed and can show a snippet (no `nosnippet`, no robots.txt block)

## Monthly checklist

- [ ] Confirm **Settings > Search generative AI** still includes your site
- [ ] Export the Generative AI report's **Pages** tab (AI clicks, impressions and CTR) for the last 28 days
- [ ] Export the regular Performance report's **Pages** tab (Web) for the same dates
- [ ] Update each key page's **AI share of impressions** (AI impressions ÷ Web impressions)
- [ ] Compare clicks and CTR on high-AI-share pages against the previous period
- [ ] In GA4, check engagement and key events for those landing pages
- [ ] Keep ChatGPT and Perplexity referral visits separate from the Google AI numbers
- [ ] Run your fixed list of unbranded questions by hand, or review your latest audit
- [ ] Note any Google announcements that month so you can explain changes

Two things trip people up: the report chart counts by property while the Pages tab counts by page, so they can disagree; and the newest days are preliminary (dotted line).

A spreadsheet with one row per page and one column per month is enough.

---

**Full guides:** [How to track AI Overview traffic in Search Console and GA4](https://beket.ai/blog/how-to-track-ai-overview-traffic/) · [How to see AI Overviews and AI Mode clicks in GA4](https://beket.ai/blog/google-analytics-generative-ai-report/) · [Search Console platform properties](https://beket.ai/blog/search-console-platform-properties/)

Maintained by [Beket AI](https://beket.ai/). Want to see whether ChatGPT, Gemini, Perplexity, Copilot or Google's AI features name your business? The [free Beket AI audit](https://beket.ai/) runs 25 prompts on any 3 of 6 engines.
