# seo-geo-launch

[![skills.sh](https://img.shields.io/badge/skills.sh-anxkhn%2Fseo--geo--launch-000000?style=flat)](https://skills.sh/anxkhn/seo-geo-launch)

An end-to-end agent skill for entity research, technical SEO, GEO/AEO (AI citation visibility), Cloudflare edge optimization (via Wrangler / Cloudflare CLI), agent discovery (`llms.txt`, Markdown negotiation, `.well-known` catalogs), and search engine registration across Google Search Console (Gemini), Bing Webmaster Tools + IndexNow (ChatGPT/Copilot), and Brave Search (Claude).

## Install

Works with OpenCode, Claude Code, Codex, Cursor, Windsurf, Cline, and other Agent Skills clients:

```bash
npx skills add anxkhn/seo-geo-launch
```

## What the skill covers

- **Extensive online presence and entity research:** gathers verified bio, projects, repositories, blog articles, talks, and social links across GitHub, personal blogs, LinkedIn, X, and developer platforms into one unified entity graph (`sameAs`, `llms.txt`, `llms-full.txt`, JSON-LD).
- **Domain and URL architecture:** root domain vs subdomains vs subfolders (`labs.yourdomain.com/<slug>/` vs cold subdomains), trailing-slash hygiene, and zero-loss `301` migrations.
- **Technical SEO and open crawling:** RFC 9309 `robots.txt` allowing all search, agent, and training crawlers (`Content-Signal: ai-train=yes, search=yes, ai-input=yes`), self-referencing canonicals, real `404`s, git-backed sitemap `<lastmod>`, and CWV thresholds (LCP, INP, CLS, TTFB).
- **Cloudflare SEO and agent discovery (`references/cloudflare-agent-discovery.md`):** Cloudflare Wrangler / `cf` CLI workflow, `_headers` with `*.pages.dev` `X-Robots-Tag: noindex`, `Content-Signal`, `Link: rel="describedby"`, `functions/_middleware.js` for `Accept: text/markdown` negotiation, `/.well-known/agent-index.json`, `/.well-known/ai-catalog.json`, and Cloudflare DNS/Bot Fight Mode checks.
- **2026-accurate JSON-LD `@graph`:** linked `Person` / `WebSite` / `ProfilePage` / `WebApplication` / `SoftwareApplication` / `SoftwareSourceCode` (`codeRepository`) / `BreadcrumbList` schemas without retired rich-result types.
- **Crawler registration (`references/indexnow-and-crawlers.md`):** Cloudflare DNS TXT/CNAME verification, Google Search Console Domain property + sitemaps, Bing Webmaster Tools + single-POST IndexNow, Brave Search URL submission, and GitHub corroboration.

## Copy-paste master prompt

Fill in the bracketed fields at the top and paste this into OpenCode, Claude Code, Codex, or Cursor to run the full setup end-to-end on your machine:

````markdown
You are going to set up full end-to-end SEO, GEO/AEO (AI search citation visibility), Cloudflare edge optimization, agent discovery, and search engine/crawler registration for my website(s).

## My details (fill these in before running)
- Name / Brand: [Your Name]
- Primary domain: [yourdomain.com]
- Active subdomains (if any): [e.g. labs.yourdomain.com, blog.yourdomain.com, or "none"]
- Local repo path(s): [e.g. ~/Repos/my-site]
- Hosting / DNS: [e.g. Cloudflare Pages + Cloudflare DNS]
- GitHub handle: [yourhandle]
- Blog URL(s): [e.g. https://blog.yourdomain.com, Hashnode, Substack, or "none"]
- Social / entity profiles (`sameAs`): [GitHub URL, X URL, LinkedIn URL, YouTube, etc.]
- Email to use for Google Search Console / Bing Webmaster Tools: [you@gmail.com]
- Browser access available for GSC, Bing, Brave, and Cloudflare dashboard: [yes / no]

## Step 0: Install the skill and check Cloudflare CLI / Wrangler
1. Install and load the playbook skill:
   ```bash
   npx skills add anxkhn/seo-geo-launch
   ```
   Read the installed `seo-geo-launch` `SKILL.md` plus both reference files (`references/cloudflare-agent-discovery.md` and `references/indexnow-and-crawlers.md`) before making any changes, and follow every rule in them.
2. Check whether **Cloudflare Wrangler** (`wrangler`) or the **Cloudflare CLI** (`cf`) is installed and authenticated (`wrangler whoami`). If my site uses Cloudflare and neither CLI is installed or logged in, prompt me to install and authenticate Wrangler (`npm install -g wrangler && wrangler login`) so you can inspect and apply Cloudflare Pages, Workers, and DNS changes directly.

## Step 1: Extensive research on my GitHub, blog, and social presence
Before writing metadata, JSON-LD, or `llms.txt`, do thorough research across my public online footprint so everything is consolidated into one consistent entity graph:
1. Inspect my GitHub profile (`[yourhandle]`): bio, pinned repositories, top starred projects, organizations, notable open-source contributions, READMEs, and live demo URLs.
2. Inspect my blog(s) and writing: key topics, flagship posts, canonical URLs, and author bio.
3. Inspect my social and developer profiles (X, LinkedIn, YouTube, npm, PyPI, Hugging Face, talks, etc.) to gather every verified link and credential.
4. Build one unified source of truth from these findings to populate `sameAs`, `/llms.txt`, `/llms-full.txt`, `/.well-known/ai-catalog.json`, `Person` JSON-LD, and `SoftwareSourceCode` (`codeRepository`) links across my site(s).

## Step 2: Full audit (live + local source)
Audit my primary domain and every active subdomain for:
1. HTTP status codes, redirect chains, and real `404` responses on unknown paths (such as `/.well-known/nonexistent-check`).
2. Initial server HTML (non-JS crawler view): `<title>` (50 to 60 chars), `<meta name="description">` (120 to 160 chars), single `<h1>`, absolute self-referencing `<link rel="canonical">`, matching `og:url`, complete Open Graph and Twitter Card tags, and explicit `width`/`height` on images.
3. Any CSR/SPA pages that ship empty initial HTML to non-JS crawlers.
4. `robots.txt`, `sitemap.xml` (canonical URLs + real `<lastmod>`), and existing JSON-LD.
5. Agent discovery files (`/llms.txt`, `/llms-full.txt`, `/.well-known/agent-index.json`, `/.well-known/ai-catalog.json`, `Link: rel="describedby"` header, `Content-Signal` header, and `Accept: text/markdown` negotiation).
6. Cloudflare configuration (preview `*.pages.dev` `X-Robots-Tag: noindex`, `www`/apex canonical `301` redirect, Full Strict SSL, Brotli, HTTP/3, and Bot Fight Mode / AI Crawl Control).

Give me a concise prioritized list of what is missing or broken, then proceed immediately to fix everything.

## Step 3: Implement Technical SEO, GEO/AEO, open crawling, and 2026 JSON-LD
In my repo(s):
1. Update `robots.txt` so **all SEO, search, AI agent, and model training crawlers are allowed**:
   - Do **not** disallow `GPTBot`, `ClaudeBot`, `Applebot-Extended`, `Google-Extended`, or any other crawler.
   - Keep `User-agent: *` with `Allow: /`, `Content-Signal: ai-train=yes, search=yes, ai-input=yes`, and `Sitemap: https://<host>/sitemap.xml`.
2. Generate or update `sitemap.xml` with only canonical `200` HTTPS URLs and real per-URL `<lastmod>` timestamps from `git log` (omit `<priority>` and `<changefreq>`).
3. Fix every missing/relative canonical, duplicate/missing `<h1>`, overly short/long `<title>` or meta description, and CSR-only page (add semantic crawler-visible fallback HTML inside the root container if SSR is not used).
4. Inject a clean 2026-accurate JSON-LD `@graph` on every page using the entity research from Step 1:
   - Homepage: `Person` (with stable `@id: https://<DOMAIN>/#person` and full `sameAs` links) + `WebSite` + `ProfilePage`.
   - Project/app pages: `WebApplication` (or `SoftwareApplication` for desktop/CLI apps) + `BreadcrumbList` + `SoftwareSourceCode` (with `codeRepository` whenever a public GitHub repo exists), all referencing `author: { "@id": "https://<DOMAIN>/#person" }`.
   - Do not include retired Google schemas (`FAQPage`, `HowTo`, `WebSite` `SearchAction`) or fabricated ratings.
5. Ensure every key page opens with a clear 40 to 60 word answer-first summary of what it is and does.

## Step 4: Cloudflare optimization and agent discovery
Apply all Cloudflare SEO and agent discovery patterns from `references/cloudflare-agent-discovery.md` (using Wrangler / Cloudflare CLI directly where available):
1. Create `/llms.txt` (compact index with `# H1`, concise `>` summary, categorized links) and `/llms-full.txt` (complete plain-text/Markdown reference populated from Step 1 research), and link `/llms.txt` in HTML via `<link rel="describedby" type="text/plain" href="/llms.txt">`.
2. Add or update `_headers` with:
   - `Link: </llms.txt>; rel="describedby"; type="text/plain"`
   - `Content-Signal: ai-train=yes, search=yes, ai-input=yes`
   - `Content-Type: text/plain; charset=utf-8` on `/llms.txt` and `/llms-full.txt`
   - `X-Robots-Tag: noindex` on `https://<pages-project>.pages.dev/*` and `https://:version.<pages-project>.pages.dev/*`
   - Security headers (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`).
3. Add `functions/_middleware.js` + `_routes.json` (for Cloudflare Pages) to:
   - Negotiate `Accept: text/markdown` (without `text/html`) on `/` to serve `/llms-full.txt` as `text/markdown; charset=utf-8` with `Content-Location: /llms-full.txt` and `Vary: Accept`, leaving normal browsers on HTML.
   - Serve `/llm.txt` as an alias to `/llms.txt`.
   - Serve `/.well-known/agent-index.json` advertising my public resources without inventing fake callable MCP/A2A endpoints.
4. Add `/.well-known/ai-catalog.json` and rewrite `/.well-known/ard.json` to it via `_redirects` (`200`).
5. Generate a 32-character hex IndexNow key (`openssl rand -hex 16`) for each host I control, place `<KEY>.txt` at each host's root containing only the key, and add a small reusable deploy script (`indexnow.mjs` or shell script) to ping `https://api.indexnow.org/indexnow`.
6. Check my Cloudflare settings via Wrangler / CLI or dashboard: Full (Strict) SSL, Always Use HTTPS, Brotli, HTTP/3, canonical `www` -> apex (or apex -> `www`) `301` redirect, and confirm Bot Fight Mode / AI Crawl Control is **not** blocking or challenging any search, agent, or training crawlers.

## Step 5: Test, deploy, and verify live
1. Run all existing tests plus new checks verifying HTML, `Accept: text/markdown`, `HEAD` requests, `llms.txt`, `/.well-known/agent-index.json`, and `/.well-known/ai-catalog.json`.
2. Commit cleanly on a feature branch (or push and deploy via Git / Wrangler once I confirm).
3. After deployment is live, verify via `curl`:
   - `200` on `/`, `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/llms-full.txt`, `/.well-known/agent-index.json`, `/.well-known/ai-catalog.json`, and `/<INDEXNOW_KEY>.txt`.
   - `robots.txt` has no AI/training bot `Disallow` blocks and declares `Content-Signal: ai-train=yes, search=yes, ai-input=yes`.
   - `Accept: text/markdown` on `/` returns `Content-Type: text/markdown`.
   - Unknown path `/.well-known/nonexistent-check` returns `404`.
   - `*.pages.dev` preview URL returns `X-Robots-Tag: noindex`.

## Step 6: Register with all major search engines and AI crawlers
Using Cloudflare CLI / DNS + my browser (pause and ask me only if a login/2FA/captcha requires my input):
1. **Google Search Console (Google Search + Gemini):**
   - Verify my apex domain as a **Domain property** (`sc-domain:<DOMAIN>`) using a Cloudflare DNS `TXT` record.
   - Submit `sitemap.xml` for my primary domain and every active subdomain.
   - Run **URL Inspection -> Request Indexing** once for my homepage and flagship pages.
2. **Bing Webmaster Tools + IndexNow (Bing + ChatGPT + Copilot + Yandex/Naver/Amazon):**
   - Sign in, import from Google Search Console (or add each host and verify via Cloudflare DNS-only `CNAME` to `verify.bing.com`), and submit `sitemap.xml` for every active host.
   - Run the IndexNow POST to `https://api.indexnow.org/indexnow` for every host I control and confirm HTTP `200` or `202`.
3. **Brave Search (Claude web search):**
   - Submit my homepage, every active subdomain homepage, and every `sitemap.xml` at `https://search.brave.com/submit-url` and confirm success.
4. **GitHub corroboration:**
   - Update my pinned/public GitHub repos so each repo's Website field points to its exact canonical URL, has a crisp 120 to 160 char About description, and has 6 to 10 relevant GitHub Topics.

## Step 7: Final report
End with a verification table covering every host (`<DOMAIN>` and each subdomain) showing:
- Entity research summary (`sameAs`, GitHub, blog, social links consolidated)
- Live HTML + JSON-LD + `llms.txt` + Markdown negotiation status
- Open crawling (`robots.txt` + `Content-Signal: ai-train=yes, search=yes, ai-input=yes`) + Cloudflare preview `noindex` status
- Google Search Console status + discovered URLs
- Bing Webmaster Tools status + IndexNow HTTP status
- Brave Search submission status
- Any remaining manual step (if any).
````

## License

MIT
