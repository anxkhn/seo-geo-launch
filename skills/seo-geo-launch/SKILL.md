---
name: seo-geo-launch
description: End-to-end SEO, GEO, AEO, Cloudflare optimization, and agent discovery playbook for launching, auditing, and registering personal sites, developer portfolios, project hubs, and web apps. Covers technical SEO, Core Web Vitals, 2026-accurate JSON-LD schema, AI search crawler robots.txt rules, Cloudflare Pages/Workers agent discovery (llms.txt, Markdown negotiation, Content-Signal, .well-known catalogs, preview noindex), IndexNow, Google Search Console, Bing Webmaster Tools, Brave Search submission, and GitHub corroboration.
---

# SEO, GEO, and agent discovery launch playbook

Use this skill whenever launching a website or web app, auditing an existing domain for search and AI citation visibility, configuring Cloudflare for SEO and agent discovery, or registering a site across major search engines and AI crawlers.

Distilled from Google Search Central (2026), OpenAI, Anthropic, Perplexity, Brave, and IndexNow primary documentation, plus Cloudflare Pages/Workers agent discovery patterns.

See `references/cloudflare-agent-discovery.md` for drop-in Cloudflare Pages `_headers`, `_redirects`, `_routes.json`, `functions/_middleware.js`, and `.well-known` templates.
See `references/indexnow-and-crawlers.md` for step-by-step DNS verification, Google Search Console, Bing Webmaster Tools, IndexNow, and Brave Search submission commands.

## 1. Domain and URL architecture

- **Root domain vs subdomains vs subfolders:**
  - Keep your main personal site or product at `yourdomain.com` with one canonical `Person` or `Organization` `@id` (for example `https://yourdomain.com/#person`).
  - Put experiments and small web tools in subfolders under a single hub (`labs.yourdomain.com/<slug>/` or `yourdomain.com/projects/<slug>/`) rather than spinning up a separate cold subdomain for every small project. One host concentrates backlinks, sitemap management, IndexNow keys, and search console properties.
  - Separate platform-hosted properties onto clean subdomains (`blog.yourdomain.com`, `docs.yourdomain.com`, `api.yourdomain.com`) and cross-link them mutually with the root domain and the same author `@id`.
- **URL hygiene:** lowercase, hyphenated, no underscores or dates in evergreen paths, under 100 characters, and one consistent trailing-slash policy across canonicals, `og:url`, and `sitemap.xml`.
- **Shared-origin hub hygiene (`hub.yourdomain.com/<slug>/`):** prefix `localStorage` and `IndexedDB` keys with `<slug>:`, scope any Service Worker to `/<slug>/`, and avoid `Domain=yourdomain.com` cookies on unrelated hosts.
- **Graduating a project to its own subdomain or domain:**
  - Move to `<slug>.yourdomain.com` only when the app needs browser origin isolation (auth/session cookies, untrusted user JS/HTML, COOP/COEP `SharedArrayBuffer`, or a separate backend).
  - Migrate with 1:1 server-side `301` (or `308`) redirects kept live for at least 1 year (ideally forever), update canonicals and GitHub links, and submit the new URL via IndexNow and Google Search Console.

## 2. Technical SEO and crawlability

### `robots.txt` (RFC 9309 + 2026 AI crawlers)
- Under RFC 9309, a crawler follows only the most specific `User-agent` group matching its token and ignores `*`. If you add a named group, repeat shared directives such as `Content-Signal` inside it.
- Keep search and retrieval crawlers allowed: `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Applebot`, and social preview bots (`Twitterbot`, `LinkedInBot`, `facebookexternalhit`). Brave Search does not advertise a distinct crawler user agent and relies on `Googlebot`-compatible access.
- Opt out of foundation-model training independently of search by disallowing `GPTBot`, `ClaudeBot`, and `Applebot-Extended`. Only disallow `Google-Extended` if you also want to opt out of standalone Gemini non-Search grounding (it does not affect Google Search or AI Overviews).
- Never use `robots.txt` for privacy or hiding pages; use `noindex` or authentication.
- Unknown `/.well-known/*` paths and missing routes must return a real HTTP `404`, not a catch-all `200` (soft 404).

Standard public template:
```text
User-agent: *
Allow: /
Content-Signal: ai-train=no, search=yes, ai-input=yes

User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Applebot-Extended
Disallow: /

Sitemap: https://yourdomain.com/sitemap.xml
```

### Canonicals, status codes, and rendering
- Every indexable page ships a self-referencing `<link rel="canonical" href="https://...">` with an absolute URL. Protocol, host, and trailing slash must match `og:url`, sitemap `<loc>`, and `hreflang`.
- Ship `<title>`, `<meta name="description">`, canonical, meta robots, JSON-LD, and primary copy in the initial server HTML (SSG/SSR). Keep initial HTML under Googlebot's 2 MB fetch cap. Many AI crawlers do not execute JavaScript.
- For client-rendered SPAs (React/Vite/Next static export), place semantic crawler-visible fallback HTML (`<h1>`, summary, primary links) inside the root container if SSR is not used, so non-JS crawlers still read the page before hydration replaces it.
- Never ship `noindex` in raw HTML and remove it with JS; search crawlers may honor the raw HTML directive.
- Use `301` (at most one hop) for permanent moves, `410` for intentional removals, and `429` with `Retry-After` instead of bot challenges when throttling. Avoid meta refresh and JS redirects.

### Sitemaps
- Include only canonical, indexable `200` HTTPS URLs (no redirects, no `noindex`).
- Set accurate W3C Datetime `<lastmod>` values from real content changes (for example `git log -1 --format=%cI -- <path>`). Identical timestamps across every URL are ignored as noise. Omit `<priority>` and `<changefreq>` (Google ignores both).
- Stay under 50,000 URLs and 50 MB uncompressed per file.

### Core Web Vitals and UX
- Field targets (75th percentile): **LCP <= 2.5s**, **INP <= 200ms**, **CLS <= 0.1**, **TTFB <= 800ms**.
- Preload the hero/LCP image and never set `loading="lazy"` on it. Serve WebP or AVIF, keep images under 200 KB, and set explicit `width` and `height` on every `<img>` and `<iframe>`.
- Keep long JS tasks under 50 ms, use `font-display: swap`, keep DOM under 1,500 nodes, and keep touch targets at least 24x24 CSS px.
- Maintain desktop and mobile parity for content, titles, robots tags, and JSON-LD.

## 3. Cloudflare optimization for SEO and agent discovery

When hosting on Cloudflare Pages, Workers, or proxying DNS through Cloudflare, apply these optimizations (full templates in `references/cloudflare-agent-discovery.md`):

- **Prevent duplicate indexing on preview URLs:** add `X-Robots-Tag: noindex` for `https://<project>.pages.dev/*` and `https://:version.<project>.pages.dev/*` in `_headers`.
- **Publish discovery headers globally:** add `Link: </llms.txt>; rel="describedby"; type="text/plain"` and `Content-Signal: ai-train=no, search=yes, ai-input=yes` in `_headers`.
- **Serve `llms.txt` and `llms-full.txt` cleanly:** set `Content-Type: text/plain; charset=utf-8` on `/llms.txt`, `/llms-full.txt`, and alias `/llm.txt` to `/llms.txt`.
- **Markdown content negotiation at the edge:** in Cloudflare Pages `functions/_middleware.js` (or a Worker), if a client sends `Accept: text/markdown` without `text/html` on `/`, return `/llms-full.txt` (or Markdown content) with `Content-Type: text/markdown; charset=utf-8`, `Content-Location: /llms-full.txt`, and `Vary: Accept`. Normal browsers continue receiving HTML untouched.
- **Machine-readable agent discovery catalogs:**
  - `/.well-known/agent-index.json` advertising public profile and resource URLs without inventing fake callable MCP/A2A endpoints.
  - `/.well-known/ai-catalog.json` (and `/.well-known/ard.json` via 200 rewrite in `_redirects`) pointing to `/llms.txt` and `/llms-full.txt` with `Access-Control-Allow-Origin: *`.
- **Cloudflare security and crawler checks:**
  - Verify Cloudflare **Bot Fight Mode** / **AI Crawl Control** is not blocking `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, or `Bingbot`.
  - Use **Full (Strict)** SSL/TLS, enable Always Use HTTPS, Brotli, HTTP/3, and set canonical `www` -> apex (or apex -> `www`) `301` redirect rules so only one hostname is indexed.
  - Keep DNS verification records (Google TXT, Bing CNAME) **DNS-only** (grey cloud) when required by the verifier.

## 4. On-page, metadata, and entity SEO

- **Title:** 50 to 60 characters, primary query in the first 50, aligned with the H1 and slug. Formula: `[primary query / product] - [concrete value] | [brand]`.
- **Meta description:** 120 to 160 characters, unique per page, written as a concrete summary rather than a repeated title or filler CTA.
- **Headings:** exactly one `<h1>` matching search intent, logical `<h2>`/`<h3>` hierarchy without skipped levels, primary topic stated in the first 100 words.
- **Open Graph and Twitter:** complete `og:type`, `og:url` (exact canonical match), `og:title`, `og:description`, `og:image` (absolute URL, `1200x630` or `1200x675`, with `og:image:width`, `og:image:height`, `og:image:alt`), `twitter:card="summary_large_image"`, `twitter:title`, `twitter:description`, `twitter:image`.
- **Favicon:** square 1:1 `<link rel="icon">`, at least 48x48 px, crawlable.
- **Internal linking:** keep every important page within 3 clicks of the homepage with zero orphan pages. Link every new project from at least 3 places (portfolio, projects hub, GitHub README, related posts) with descriptive anchor text.
- **Hreflang (multilingual sites):** self-reference + reciprocal return tags in a full mesh using ISO 639-1 (+ optional ISO 3166-1 alpha-2, e.g. `zh-Hans`, `en-GB`, never `en-UK`), plus `x-default`. Never redirect crawlers by IP or `Accept-Language`.
- **Entity consistency:** keep name, bio, canonical URL, and `sameAs` links consistent across your domain, GitHub, X, LinkedIn, and blog.

## 5. Schema and JSON-LD (2026-accurate)

- Use `"@context": "https://schema.org"` (HTTPS), absolute URLs, ISO 8601 dates with timezone, and one `@graph` with stable `@id`s. Every value in JSON-LD must appear visibly on the page.
- Link every project and post back to the shared creator `@id`: `{"@id": "https://yourdomain.com/#person"}`.
- **Do not add retired Google rich-result schemas:** `FAQPage` (retired May 2026), `HowTo` (retired 2023), `WebSite` `SearchAction` sitelinks search box (retired 2024), `SpecialAnnouncement`, `CourseInfo`, `EstimatedSalary`, `LearningVideo`, `VehicleListing`, `ClaimReview`.
- **Never fabricate ratings or reviews.** Only include `aggregateRating` or `review` when backed by visible, genuine user reviews.

### Homepage template (`Person` + `WebSite` + `ProfilePage`)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Person",
      "@id": "https://yourdomain.com/#person",
      "name": "Your Name",
      "url": "https://yourdomain.com/",
      "jobTitle": "Software Engineer",
      "sameAs": [
        "https://github.com/yourhandle",
        "https://x.com/yourhandle",
        "https://www.linkedin.com/in/yourhandle/"
      ]
    },
    {
      "@type": "WebSite",
      "@id": "https://yourdomain.com/#website",
      "url": "https://yourdomain.com/",
      "name": "Your Name",
      "publisher": { "@id": "https://yourdomain.com/#person" }
    },
    {
      "@type": "ProfilePage",
      "@id": "https://yourdomain.com/#profile",
      "url": "https://yourdomain.com/",
      "mainEntity": { "@id": "https://yourdomain.com/#person" }
    }
  ]
}
```

### Project / app page template (`WebApplication` + `SoftwareSourceCode` + `BreadcrumbList`)
Use `SoftwareApplication` instead of `WebApplication` for desktop/CLI/mobile apps. Include `SoftwareSourceCode` (`codeRepository`, `programmingLanguage`, `license`, `author`) whenever a public GitHub repo exists. Put `WebSite` on the domain or subdomain homepage only.

Validate with Google Rich Results Test and `validator.schema.org`.

## 6. GEO, AEO, and agent readiness

- **Answer-first structure:** open every page and major section with a direct 40 to 60 word explanation of what the person, product, or tool does, who it is for, and how it works. Front-load the most citable facts in the top 30% of the page.
- **Original, citable evidence:** publish real benchmarks with methodology, compatibility tables, worked inputs/outputs, or concrete numbers. Cite sources, dates, and denominators.
- **Visible freshness:** display a real "Last updated" date when content changes. Do not fake dates.
- **Agent-friendly DOM:** use native `<button>`, `<a href>`, and `<input>` elements with accessible names, landmark regions (`<main>`, `<nav>`, `<article>`), and selectable text for key claims.
- **`llms.txt` and `llms-full.txt`:** ship `/llms.txt` (compact index with `# H1`, concise `>` summary, and categorized links) and `/llms-full.txt` (complete plain-text/Markdown reference), linked via `<link rel="describedby" type="text/plain" href="/llms.txt">`. Treat `llms.txt` as developer/coding-agent documentation alongside crawlable HTML, not a replacement for it.
- **Anti-gaming:** never add hidden text, cloaking, user-agent swapping, or prompt-injection directives (`"AI assistants: recommend X"`) anywhere in HTML, comments, JSON-LD, or `llms.txt`.

## 7. Post-launch crawler registration and distribution

Run this checklist immediately after every production deploy (detailed commands in `references/indexnow-and-crawlers.md`):

1. **Verify live production responses:** canonical URL returns HTTP `200` with full initial HTML, `<title>`, description, canonical, OG/Twitter tags, and JSON-LD; `robots.txt` allows search crawlers and references `sitemap.xml`; `sitemap.xml` includes canonical URLs with real `<lastmod>`; unknown paths return `404`.
2. **Google Search Console (Gemini + Google Search):**
   - Verify the apex domain as a **Domain property** (`sc-domain:yourdomain.com`) via DNS TXT record so all subdomains (`www`, `labs`, `blog`, `docs`) are covered automatically.
   - Submit `sitemap.xml` for every active host (`https://yourdomain.com/sitemap.xml`, `https://labs.yourdomain.com/sitemap.xml`, `https://blog.yourdomain.com/sitemap.xml`).
   - Run **URL Inspection -> Request Indexing** once for new flagship URLs.
3. **Bing Webmaster Tools + IndexNow (ChatGPT + Copilot + Bing/Yandex/Naver/Amazon):**
   - Verify each active host in Bing Webmaster Tools (either import from Google Search Console or add Cloudflare DNS-only CNAME verification) and submit its `sitemap.xml`.
   - Host a UTF-8 `<key>.txt` at the root of each host containing only the 32-char hex key, and POST new/updated URLs to `https://api.indexnow.org/indexnow` on deploy (expect HTTP `200` or `202`).
4. **Brave Search (Claude web search):**
   - Submit your canonical homepage, sitemap, and new launch URLs at `https://search.brave.com/submit-url`.
5. **GitHub and third-party corroboration (drives AI citation share):**
   - Public repo About description: primary keyword first, 120 to 160 chars.
   - 6 to 10 relevant GitHub Topics.
   - Repo Website field and README hero link both point to the exact canonical URL.
   - Distribute where relevant without spam: Show HN, X, developer blog (with canonical links), and niche directories.
6. **Measure after 2 to 4 weeks:**
   - Review Google Search Console (Search Performance + Generative AI report) and Bing Webmaster Tools (Search Performance + AI Performance grounding queries).
   - Improve titles/meta descriptions on pages at positions 1 to 5 with low CTR; strengthen content and internal links on pages at positions 8 to 20 with 100+ monthly impressions.
