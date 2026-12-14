# rogue-cybersecurity-site

Source for the public research website **https://roguecybersecurity.com**, the site of the
Rogue Cybersecurity independent personal research project. It publishes clean,
defender-oriented research notes, starting with work on MCP (Model Context Protocol)
tool poisoning.

## Structure

```
.
├── index.html                 Home: what the project is, current focus, latest notes
├── research.html              Research notes index
├── about.html                 Mission, principles, responsible disclosure
├── 404.html                   Not-found page (served automatically by Cloudflare Pages)
├── favicon.svg                Site icon
├── css/
│   └── style.css              Single shared stylesheet (light and dark via prefers-color-scheme)
├── research/
│   ├── mcp-tool-poisoning-template.html   Placeholder note layout (noindex, not a finding)
│   └── _TEMPLATE.md           How to turn a sanitized draft into a page + sanitization checklist
├── .well-known/
│   └── security.txt           RFC 9116 security contact (contact is a TODO placeholder)
├── _headers                   Security headers for Cloudflare Pages
├── _redirects                 Reserved for path redirects (www -> apex uses a Redirect Rule)
├── robots.txt
├── sitemap.xml
├── README.md
└── DEPLOY.md                  Step-by-step GitHub + Cloudflare Pages checklist
```

## Design

- Plain HTML and CSS. No build step, no JavaScript, no frameworks.
- No third-party trackers, analytics, external fonts, scripts, or CDN assets. System fonts only.
- Follows the visitor's light or dark preference, is mobile responsive, and includes a skip link,
  landmarks, visible focus styles, and semantic headings.
- Strict Content-Security-Policy. Pages must not use inline `style=""`, `<style>`, `<script>`,
  or inline event handlers.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080/
```

The local server does not apply `_headers`, `_redirects`, or `404.html`. Check those after deploying.

## Deployment

Cloudflare Pages deploys from the `main` branch of this repository with no build command and
the repository root (`/`) as the output directory. See [DEPLOY.md](DEPLOY.md).

Everything in this repository is publicly served, including `README.md`, `DEPLOY.md`, and
`research/_TEMPLATE.md`. Never commit secrets, raw logs, or unsanitized research here.

## Publishing a research note

Follow [research/_TEMPLATE.md](research/_TEMPLATE.md). Every note must be sanitized, reviewed,
and approved before it is published.
