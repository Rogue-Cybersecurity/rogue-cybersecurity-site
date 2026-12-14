# rogue-cybersecurity-site

Source for the public research website **https://roguecybersecurity.com**, the site of the
Rogue Cybersecurity independent personal research project. It publishes clean,
defender-oriented research notes, starting with work on MCP (Model Context Protocol)
tool poisoning.

## Structure

Site files live in `public/`, which is the Cloudflare Pages build output directory. Project
docs stay at the repository root, outside `public/`, so they are not served by the website
(they are still visible in this public GitHub repository).

```
.
├── public/                    Published site: the Pages build output directory
│   ├── index.html             Home: what the project is, current focus, latest notes
│   ├── research.html          Research notes index
│   ├── about.html             Mission, principles, responsible disclosure
│   ├── 404.html               Not-found page (served automatically by Cloudflare Pages)
│   ├── favicon.svg            Site icon
│   ├── css/
│   │   └── style.css          Single shared stylesheet (light and dark via prefers-color-scheme)
│   ├── research/
│   │   └── mcp-tool-poisoning-template.html   Placeholder note layout (noindex, not a finding)
│   ├── .well-known/
│   │   └── security.txt       RFC 9116 security contact (contact is a TODO placeholder)
│   ├── _headers               Security headers for Cloudflare Pages
│   ├── _redirects             Reserved for path redirects (www -> apex uses a Redirect Rule)
│   ├── robots.txt
│   └── sitemap.xml
├── research/
│   └── _TEMPLATE.md           Contributor guide: sanitized draft to page + sanitization checklist
├── README.md
├── DEPLOY.md                  Step-by-step GitHub + Cloudflare Pages checklist
└── .gitignore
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
python3 -m http.server 8080 --directory public
# open http://localhost:8080/
```

The local server does not apply `_headers`, `_redirects`, or `404.html`. Check those after deploying.

## Deployment

Cloudflare Pages deploys from the `main` branch of this repository with no build command and
the `public` directory as the build output directory. See [DEPLOY.md](DEPLOY.md).

Only the contents of `public/` are published by Cloudflare Pages, so `README.md`, `DEPLOY.md`, and
`research/_TEMPLATE.md` are not served by the website. This repository is public, though, so
those files are visible on GitHub. Never commit secrets, raw logs, unsanitized research, or
unreviewed drafts to any branch here.

## Publishing a research note

Follow [research/_TEMPLATE.md](research/_TEMPLATE.md). Every note must be sanitized, reviewed,
and approved before it is published.
