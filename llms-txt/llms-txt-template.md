# llms.txt template

llms.txt is a plain-text Markdown file at the root of your site that summarizes the site and links its key pages for AI tools. You don't need to pay for one: common SEO plugins generate it, docs platforms like Mintlify and GitBook publish one automatically, and it's simple to write by hand.

**Set expectations first.** When Beket AI checked 3,844 websites that AI engines cited in its audits (November 21, 2026), about half had an llms.txt file, and there was no link between having one and being cited more often. Fix crawler access and structured data first; treat llms.txt as a low-cost extra.

## Template

Save as `https://www.example.com/llms.txt`:

```markdown
# Example Plumbing Co.

> Licensed residential plumbers serving Seattle and the Eastside since 2009.
> Emergency service 24/7. Free estimates on repiping and water heaters.

## Services

- [Water heater installation](https://example.com/water-heaters/): tank and tankless, same-week installs
- [Repiping](https://example.com/repiping/): PEX and copper, permits included

## About

- [Service area](https://example.com/service-area/): cities and ZIP codes we cover
- [Pricing](https://example.com/pricing/): flat-rate prices for common jobs
```

## Check your own llms.txt in two minutes

- [ ] Open `https://yoursite.com/llms.txt`. A working file shows plain text starting with a `# Your Site Name` heading, not your 404 page or homepage.
- [ ] Every link works and the description is current. An out-of-date summary can mislead any tool that reads it.
- [ ] In your server logs or CDN, filter requests to `/llms.txt` and look at the user agents, to see whether anything actually fetches it.

---

**Full guides:** [llms.txt generator: 8 tools compared](https://beket.ai/blog/llms-txt-generator/) · [Does llms.txt work? What cited sites show](https://beket.ai/blog/does-llms-txt-work/)

Maintained by [Beket AI](https://beket.ai/). Want to see whether ChatGPT, Gemini, Perplexity, Copilot or Google's AI features name your business? The [free Beket AI audit](https://beket.ai/) runs 25 prompts on any 3 of 6 engines.
