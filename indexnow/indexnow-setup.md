# IndexNow setup

IndexNow lets you tell participating search engines, including Bing (which grounds Microsoft Copilot), that a URL was added, updated or deleted.

## 1. Check whether your platform already does it

- **Cloudflare (any plan):** enable **Crawler Hints**.
- **WordPress:** Microsoft's IndexNow plugin, Rank Math's Instant Indexing module, or Yoast SEO Premium.
- **Shopify, Wix, GoDaddy, Duda, Drupal, Joomla and others:** check your platform settings or app store.
- **Custom site or headless CMS:** follow the steps below.

Pick **one** sender. A plugin and Cloudflare sending the same URLs means duplicate pings.

## 2. Generate a key

8 to 128 characters: letters, numbers and dashes.

```bash
openssl rand -hex 16
# example output: 3f9c2a7e1b8d4c6f9a0e5d2b7c4a1f8e
```

## 3. Host the key file

A UTF-8 text file named after the key, containing only the key, at your site root:

```text
https://www.example.com/3f9c2a7e1b8d4c6f9a0e5d2b7c4a1f8e.txt
```

## 4. Send your first ping

One URL (URL-encoded):

```bash
curl -i "https://api.indexnow.org/indexnow?url=https%3A%2F%2Fwww.example.com%2Fpricing%2F&key=3f9c2a7e1b8d4c6f9a0e5d2b7c4a1f8e"
```

Several URLs (up to 10,000 per POST):

```bash
curl -i -X POST "https://api.indexnow.org/indexnow" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{
    "host": "www.example.com",
    "key": "3f9c2a7e1b8d4c6f9a0e5d2b7c4a1f8e",
    "urlList": [
      "https://www.example.com/pricing/",
      "https://www.example.com/blog/new-post/"
    ]
  }'
```

Send to one endpoint only, and ping each URL as it changes rather than in a nightly batch.

## 5. Read the response

| Code | Meaning | What to do |
|---|---|---|
| 200 | URL received | Nothing. Received, not indexed |
| 202 | Received, key check pending | Normal on your first ping |
| 400 | Bad request | Check the JSON or URL format |
| 403 | Key not valid | Key file missing, not public, or wrong content |
| 422 | URL doesn't match host or key | URLs from another domain or a mismatched key |
| 429 | Too many requests | Slow down; check Retry-After; stop resending unchanged URLs |

## Common mistakes

- [ ] Key file is public (not behind a login, firewall rule or wrong folder)
- [ ] File name is exactly `{key}.txt`
- [ ] GET URLs are encoded
- [ ] Key file is live before the first ping
- [ ] Unchanged URLs aren't resubmitted on a timer
- [ ] Only one sender is active
- [ ] Pinged pages are crawlable by Bingbot and not noindex

---

**Full guide:** [IndexNow: how to set it up for Bing and Copilot](https://beket.ai/blog/indexnow-setup-guide/)

Maintained by [Beket AI](https://beket.ai/). Want to see whether ChatGPT, Gemini, Perplexity, Copilot or Google's AI features name your business? The [free Beket AI audit](https://beket.ai/) runs 25 prompts on any 3 of 6 engines.
