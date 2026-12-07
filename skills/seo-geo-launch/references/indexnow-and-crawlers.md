# IndexNow and crawler registration reference

Step-by-step verification and submission flow for Google (Gemini), Bing + IndexNow (ChatGPT / Copilot), and Brave Search (Claude).

## 1. Live pre-flight verification

Before submitting to any search engine, verify the live production site from the command line:

```bash
# Check HTTP 200, Link header, Content-Signal, and Markdown negotiation
curl -sI https://yourdomain.com/ | grep -iE '^(http|content-type|link|content-signal|vary)'
curl -sI -H "Accept: text/markdown" https://yourdomain.com/ | grep -iE '^(http|content-type|content-location)'

# Check real 404 on unknown paths (must be 404, not 200)
curl -sI https://yourdomain.com/.well-known/nonexistent-check | head -n 1

# Check robots.txt, sitemap.xml, and llms.txt
curl -sS https://yourdomain.com/robots.txt
curl -sS https://yourdomain.com/sitemap.xml | head -n 40
curl -sI https://yourdomain.com/llms.txt | head -n 5

# Check Cloudflare Pages preview noindex (if using Pages)
curl -sI https://<your-pages-project>.pages.dev/ | grep -i x-robots-tag
```

## 2. Google Search Console (Google Search + Gemini)

1. Open `https://search.google.com/search-console`.
2. Add property -> choose **Domain** (not URL prefix) -> enter `yourdomain.com`.
   - A Domain property (`sc-domain:yourdomain.com`) automatically covers `https://yourdomain.com`, `www`, and every subdomain (`labs.`, `blog.`, `docs.`).
3. Copy the `google-site-verification=...` TXT value and add it as a `TXT` record on `@` in Cloudflare DNS.
4. Click **Verify**.
5. Open **Sitemaps** and submit:
   - `https://yourdomain.com/sitemap.xml`
   - Any active subdomain sitemaps (`https://labs.yourdomain.com/sitemap.xml`, `https://blog.yourdomain.com/sitemap.xml`).
6. Confirm status is **Success** and the discovered URL count matches your sitemap.
7. For brand-new flagship pages, paste the canonical URL into **URL Inspection** and click **Request Indexing** once.

## 3. Bing Webmaster Tools + IndexNow (Bing + ChatGPT + Copilot)

1. Open `https://www.bing.com/webmasters`.
2. Sign in with Google (allows 1-click import from Google Search Console) or Microsoft.
3. Add each active host (`https://yourdomain.com/`, plus any subdomains like `https://labs.yourdomain.com/` and `https://blog.yourdomain.com/`).
   - If verifying manually via DNS, add the Bing `CNAME` record (`<hash>` -> `verify.bing.com`) in Cloudflare DNS with **DNS only** (grey cloud).
4. Submit `sitemap.xml` for each verified host under **Sitemaps**.
5. Set up **IndexNow** on every static/self-hosted host you control:
   - Generate a 32-character lowercase hex key:
     ```bash
     openssl rand -hex 16
     ```
   - Save `<KEY>.txt` at the root of your site containing only `<KEY>` (UTF-8, no extra text) and deploy it.
   - Verify `https://yourdomain.com/<KEY>.txt` returns HTTP `200` with the exact key.
   - Submit your URLs in one POST request (IndexNow shares submissions across Bing, Copilot/ChatGPT search, Yandex, Naver, Seznam, and Amazon):
     ```bash
     curl -sS -i -X POST https://api.indexnow.org/indexnow \
       -H "Content-Type: application/json; charset=utf-8" \
       -d '{
         "host": "yourdomain.com",
         "key": "<KEY>",
         "keyLocation": "https://yourdomain.com/<KEY>.txt",
         "urlList": [
           "https://yourdomain.com/",
           "https://yourdomain.com/projects/"
         ]
       }'
     ```
   - Expect HTTP `200` (received) or `202` (accepted, key check pending).
   - Note: IndexNow treats each subdomain (`labs.yourdomain.com`, `yourdomain.com`) as a separate host; each host needs its own `<KEY>.txt` and its own POST request.

## 4. Brave Search (Claude web search)

Brave Search does not have a separate webmaster dashboard; it uses URL submission plus `robots.txt` + `sitemap.xml` discovery.

1. Open `https://search.brave.com/submit-url`.
2. Submit:
   - `https://yourdomain.com/`
   - `https://yourdomain.com/sitemap.xml`
   - Any active subdomain homepages and sitemaps (`https://labs.yourdomain.com/sitemap.xml`, `https://blog.yourdomain.com/sitemap.xml`).
3. Confirm each submission returns success.

## 5. Crawler user-agent quick reference (2026)

| Crawler | Purpose | Recommended policy |
| --- | --- | --- |
| `Googlebot` | Google Search, AI Overviews, Gemini search grounding | Allow |
| `Bingbot` | Bing Search, Copilot, ChatGPT search index | Allow |
| `OAI-SearchBot` | ChatGPT Search indexing | Allow |
| `ChatGPT-User` | Live user-triggered ChatGPT browsing | Allow |
| `Claude-SearchBot` | Claude web search indexing | Allow |
| `Claude-User` | Live user-triggered Claude browsing | Allow |
| `PerplexityBot` | Perplexity search indexing | Allow |
| `Perplexity-User` | Live user-triggered Perplexity browsing | Allow |
| `Applebot` | Apple Search / Siri / Spotlight | Allow |
| `GPTBot` | OpenAI model training | Disallow (if opting out of training) |
| `ClaudeBot` | Anthropic model training | Disallow (if opting out of training) |
| `Applebot-Extended` | Apple AI training | Disallow (if opting out of training) |
| `Google-Extended` | Gemini training + non-Search grounding | Optional disallow |
