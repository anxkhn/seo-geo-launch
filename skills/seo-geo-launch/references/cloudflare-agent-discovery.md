# Cloudflare SEO and agent discovery reference

Drop-in templates for Cloudflare Pages, Cloudflare Workers, and Cloudflare DNS to maximize search indexing, prevent preview duplication, and make a site cleanly discoverable by AI agents.

## 1. `_headers` (Cloudflare Pages)

Place at the root of your published output directory:

```text
/*
  Referrer-Policy: strict-origin-when-cross-origin
  Strict-Transport-Security: max-age=31536000; includeSubDomains
  X-Content-Type-Options: nosniff
  X-Frame-Options: DENY
  Link: </llms.txt>; rel="describedby"; type="text/plain"
  Content-Signal: ai-train=yes, search=yes, ai-input=yes

/llms.txt
  Content-Type: text/plain; charset=utf-8

/llms-full.txt
  Content-Type: text/plain; charset=utf-8

/.well-known/ai-catalog.json
  Content-Type: application/json; charset=utf-8
  Access-Control-Allow-Origin: *

/.well-known/ard.json
  Content-Type: application/json; charset=utf-8
  Access-Control-Allow-Origin: *

https://<your-pages-project>.pages.dev/*
  X-Robots-Tag: noindex

https://:version.<your-pages-project>.pages.dev/*
  X-Robots-Tag: noindex
```

Why this matters:
- `X-Robots-Tag: noindex` on `*.pages.dev` stops Google and Bing from indexing Cloudflare Pages preview deployments as duplicate copies of your custom domain.
- `Link: </llms.txt>; rel="describedby"; type="text/plain"` advertises your agent-readable summary on every HTTP response.
- `Content-Signal` declares machine-readable usage preferences alongside `robots.txt`.

## 2. `_redirects` (Cloudflare Pages)

```text
/.well-known/ard.json /.well-known/ai-catalog.json 200
/llm.txt /llms.txt 200
```

Add permanent 1:1 `301` redirects here whenever moving a page or graduating a project to a new URL.

## 3. `functions/_middleware.js` (Markdown negotiation + agent index)

Pairs with `_routes.json` so only the negotiated routes invoke the Function (saving Worker invocations on static assets):

### `_routes.json`
```json
{
  "version": 1,
  "include": [
    "/",
    "/llms.txt",
    "/llm.txt",
    "/llms-full.txt",
    "/.well-known/agent-index.json"
  ],
  "exclude": []
}
```

### `functions/_middleware.js`
```js
const LLM_PATHS = new Set(["/llms.txt", "/llm.txt", "/llms-full.txt"]);
const POLICY = "ai-train=yes, search=yes, ai-input=yes";
const DISCOVERY_LINK = '</llms.txt>; rel="describedby"; type="text/plain"';

function prefersMarkdown(accept = "") {
  return /text\/markdown/i.test(accept) && !/text\/html/i.test(accept);
}

export async function onRequest(context) {
  const { request } = context;
  const url = new URL(request.url);
  const { pathname } = url;

  if (pathname === "/.well-known/agent-index.json") {
    if (!["GET", "HEAD"].includes(request.method)) {
      return new Response("Method Not Allowed", {
        status: 405,
        headers: { Allow: "GET, HEAD" },
      });
    }
    const body = JSON.stringify({
      name: "Your Name",
      description: "Public profile resources. No callable A2A or MCP agents are advertised.",
      agents: [],
      resources: {
        profile: `${url.origin}/llms.txt`,
        fullProfile: `${url.origin}/llms-full.txt`,
        website: `${url.origin}/`,
      },
    });
    return new Response(request.method === "HEAD" ? null : body, {
      headers: {
        "Content-Type": "application/json; charset=utf-8",
        "Cache-Control": "public, max-age=300",
        "X-Content-Type-Options": "nosniff",
        "Content-Signal": POLICY,
        Link: DISCOVERY_LINK,
      },
    });
  }

  if (LLM_PATHS.has(pathname) && ["GET", "HEAD"].includes(request.method)) {
    const source =
      pathname === "/llm.txt"
        ? await context.env.ASSETS.fetch(new URL("/llms.txt", request.url))
        : await context.next();
    const response = new Response(request.method === "HEAD" ? null : source.body, source);
    if (source.status === 200) {
      response.headers.set("Content-Type", "text/plain; charset=utf-8");
    }
    response.headers.set("Link", DISCOVERY_LINK);
    response.headers.set("Content-Signal", POLICY);
    return response;
  }

  if (pathname === "/" && ["GET", "HEAD"].includes(request.method)) {
    const accept = request.headers.get("Accept") || "";
    const markdown = prefersMarkdown(accept);
    const source = markdown
      ? await context.env.ASSETS.fetch(new URL("/llms-full.txt", request.url))
      : await context.next();
    const response = new Response(request.method === "HEAD" ? null : source.body, source);
    response.headers.set("Link", DISCOVERY_LINK);
    response.headers.append("Vary", "Accept");
    response.headers.set("CDN-Cache-Control", "no-store");
    response.headers.set("Content-Signal", POLICY);
    if (markdown && source.status === 200) {
      response.headers.set("Content-Type", "text/markdown; charset=utf-8");
      response.headers.set("Content-Location", "/llms-full.txt");
    }
    return response;
  }

  return context.next();
}
```

## 4. `.well-known/ai-catalog.json`

```json
{
  "specVersion": "1.0",
  "host": {
    "displayName": "Your Name",
    "identifier": "https://yourdomain.com/"
  },
  "entries": [
    {
      "identifier": "urn:air:yourdomain.com:profile:index",
      "displayName": "Your Name public profile",
      "type": "text/plain",
      "url": "https://yourdomain.com/llms.txt",
      "description": "Concise public profile, projects, writing, and links. Markdown served as plain text.",
      "representativeQueries": [
        "What does Your Name work on?",
        "What projects has Your Name built?"
      ]
    },
    {
      "identifier": "urn:air:yourdomain.com:profile:full",
      "displayName": "Your Name full profile",
      "type": "text/plain",
      "url": "https://yourdomain.com/llms-full.txt",
      "description": "Complete career history, technical skills, projects, and references. Markdown served as plain text.",
      "representativeQueries": [
        "Summarize Your Name's engineering background.",
        "List Your Name's open-source contributions and projects."
      ]
    }
  ]
}
```

## 5. Cloudflare CLI (Wrangler / `cf`) and dashboard checklist

- **CLI setup (recommended so agents can apply changes directly):**
  ```bash
  # Check Wrangler authentication (or install via npm i -g wrangler)
  wrangler whoami
  # Or check Cloudflare CLI if installed
  cf --version
  ```
- **SSL/TLS:** set Encryption Mode to **Full (Strict)** and enable **Always Use HTTPS** and **Automatic HTTPS Rewrites**.
- **Speed:** enable **Brotli**, **HTTP/3 (with QUIC)**, and **Early Hints**.
- **Canonical hostname redirect:** add a Cloudflare Redirect Rule so `www.yourdomain.com/*` permanently redirects (`301`) to `https://yourdomain.com/$1` (or vice versa) to avoid split indexing.
- **Security -> Bots / AI Crawl Control:**
  - Confirm **Bot Fight Mode** / **Super Bot Fight Mode** and **AI Crawl Control** allow all search, agent, and training crawlers (`Googlebot`, `Google-Extended`, `Bingbot`, `OAI-SearchBot`, `GPTBot`, `Claude-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Applebot`, `Applebot-Extended`). Do not block or challenge any AI or search crawler.
- **DNS verification records:**
  - Google Search Console Domain property: add `TXT` record on `@` with value `google-site-verification=<token>`.
  - Bing Webmaster Tools: add `CNAME` record (`<bing-hash>` -> `verify.bing.com`) with **Proxy status = DNS only** (grey cloud).
