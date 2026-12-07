# seo-geo-launch

[![skills.sh](https://img.shields.io/badge/skills.sh-anxkhn%2Fseo--geo--launch-000000?style=flat)](https://skills.sh/anxkhn/seo-geo-launch)

An end-to-end agent skill for technical SEO, GEO/AEO (AI citation visibility), Cloudflare edge optimization, agent discovery (`llms.txt`, Markdown negotiation, `.well-known` catalogs), and search engine registration across Google Search Console (Gemini), Bing Webmaster Tools + IndexNow (ChatGPT/Copilot), and Brave Search (Claude).

## Install

Works with OpenCode, Claude Code, Codex, Cursor, Windsurf, Cline, and other Agent Skills clients:

```bash
npx skills add anxkhn/seo-geo-launch
```

## What the skill covers

- **Domain and URL architecture:** root domain vs subdomains vs subfolders (`labs.yourdomain.com/<slug>/` vs cold subdomains), trailing-slash hygiene, and zero-loss `301` migrations.
- **Technical SEO and Core Web Vitals:** RFC 9309 `robots.txt` with 2026 AI search vs training crawler splits, self-referencing canonicals, real `404`s, git-backed sitemap `<lastmod>`, and CWV thresholds (LCP, INP, CLS, TTFB).
- **Cloudflare SEO and agent discovery (`references/cloudflare-agent-discovery.md`):** `_headers` with `*.pages.dev` `X-Robots-Tag: noindex`, `Content-Signal`, `Link: rel="describedby"`, `functions/_middleware.js` for `Accept: text/markdown` negotiation, `/.well-known/agent-index.json`, `/.well-known/ai-catalog.json`, and Cloudflare DNS/Bot Fight Mode checks.
- **2026-accurate JSON-LD `@graph`:** linked `Person` / `WebSite` / `ProfilePage` / `WebApplication` / `SoftwareApplication` / `SoftwareSourceCode` (`codeRepository`) / `BreadcrumbList` schemas without retired rich-result types.
- **Crawler registration (`references/indexnow-and-crawlers.md`):** Cloudflare DNS TXT/CNAME verification, Google Search Console Domain property + sitemaps, Bing Webmaster Tools + single-POST IndexNow, Brave Search URL submission, and GitHub corroboration.

## License

MIT
