# Deploy checklist: roguecybersecurity.com on Cloudflare Pages

Owner: Chris (Csec). Everything below is done by the owner. No bot holds GitHub or
Cloudflare credentials, and nothing here has been pushed, deployed, or changed in DNS.

Target repository: **https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site**
(public, default branch `main`).

---

## 1. Site structure and purpose

```
rogue-cybersecurity-site/
├── index.html                 Home: what the project is, MCP tool-poisoning focus, latest notes
├── research.html              Research notes index
├── about.html                 Mission, principles, responsible disclosure stance
├── 404.html                   Not-found page (Cloudflare Pages serves it automatically)
├── favicon.svg                Site icon
├── css/
│   └── style.css              Single shared stylesheet, light and dark via prefers-color-scheme
├── research/
│   ├── mcp-tool-poisoning-template.html   Placeholder note layout (labelled template, noindex)
│   └── _TEMPLATE.md           Publishing guide + sanitization checklist
├── .well-known/
│   └── security.txt           RFC 9116 security contact (placeholder marked TODO)
├── _headers                   Security headers
├── _redirects                 Reserved for path redirects (www -> apex uses a Redirect Rule)
├── robots.txt
├── sitemap.xml
├── .gitignore
├── README.md
└── DEPLOY.md                  This checklist
```

**Purpose:** the public site of the Rogue Cybersecurity independent personal research
project. It publishes clean, sanitized, defender-oriented research notes, starting with
MCP (Model Context Protocol) tool poisoning. It is plain HTML/CSS with no build step, no
JavaScript, and no third-party trackers, analytics, fonts, or scripts. No research
findings are published yet; the only note page is a clearly labelled placeholder template.

---

## 2. Push the site to GitHub

### Repository state (checked read-only, Dec 13, 2026, about 9:36 PM ET)

```
$ git ls-remote https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site.git
(no output, exit code 0)
```

No refs were returned, and the GitHub API reports "This repository is empty." So the repo
has **no commits yet**, and the steps below push a fresh history. If you add a README or
LICENSE on GitHub before pushing, skip to "If the repo is no longer empty" at the end of
this section.

### 2a. Unzip

Download `rogue-cybersecurity-site.zip` and unzip it. The files are at the root of the zip.

```bash
mkdir -p ~/rogue-cybersecurity-site
cd ~/rogue-cybersecurity-site
unzip ~/Downloads/rogue-cybersecurity-site.zip
ls -la          # should show index.html, _headers, .well-known, css, research, ...
```

### 2b. Git CLI (recommended)

```bash
cd ~/rogue-cybersecurity-site
git init -b main
git add -A
git status                    # confirm .well-known/security.txt, _headers, _redirects are listed
git commit -m "Initial site: static research site for roguecybersecurity.com"
git remote add origin https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site.git
git push -u origin main
```

If you use the GitHub CLI and are logged in (`gh auth status`):

```bash
gh auth setup-git             # lets git push over HTTPS using your gh login
git push -u origin main
```

Otherwise git will prompt for credentials. Use a browser login or a personal access token
with repo access. Never paste a token into a file in the repo.

Verify:

```bash
git ls-remote https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site.git
# expect: <sha>  HEAD  and  <sha>  refs/heads/main
```

Also check on github.com that `.well-known/security.txt` appears in the file list.

### 2c. GitHub web upload (alternative, not recommended)

1. Open https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site
2. Click **uploading an existing file**.
3. Drag in the files and folders from the unzipped folder.
4. Commit to `main`.

Caveats: browser upload often skips dot-folders and dot-files such as `.well-known/` and
`.gitignore`, and drag-and-drop of folders behaves differently across browsers. If you use
this route, check afterwards that `.well-known/security.txt` is in the repo. If it is
missing, add it with **Add file > Create new file**, typing `.well-known/security.txt` as
the name. The CLI route avoids this.

### If the repo is no longer empty

If a README, LICENSE, or .gitignore was added on GitHub, either clone and copy:

```bash
git clone https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site.git ~/rcs-clone
cp -a ~/rogue-cybersecurity-site/. ~/rcs-clone/
cd ~/rcs-clone
git add -A && git commit -m "Initial site: static research site for roguecybersecurity.com"
git push origin main
```

or rebase on top of the remote commit from the unzipped folder:

```bash
cd ~/rogue-cybersecurity-site
git init -b main && git add -A && git commit -m "Initial site"
git remote add origin https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site.git
git pull --rebase origin main
git push -u origin main
```

### Recommended repo hardening (after the first push)

- Turn on MFA or passkeys on the GitHub account.
- Settings > Branches: protect `main` (require pull requests if you want review before publishing).
- Settings > Code security: enable secret scanning and push protection.

---

## 3. Cloudflare Pages

### 3a. Create the Pages project

1. Log in to the Cloudflare dashboard and open **Workers & Pages**.
2. Click **Create**, choose the **Pages** tab, then **Connect to Git**.
   (If the dashboard only offers Workers, choose **Import an existing Git repository**
   under Pages; the flow is the same.)
3. Authorize the Cloudflare Pages GitHub app for the **Rogue-Cybersecurity** account, and
   give it access to **only** `rogue-cybersecurity-site`.
4. Select **Rogue-Cybersecurity/rogue-cybersecurity-site** and click **Begin setup**.
5. Build settings:
   - **Project name:** `rogue-cybersecurity-site` (gives `rogue-cybersecurity-site.pages.dev`)
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** leave empty
   - **Build output directory:** `/` (repository root)
   - Root directory, environment variables: leave default or empty. None are needed.
6. Click **Save and Deploy**. Wait for the deployment to succeed, then open
   `https://rogue-cybersecurity-site.pages.dev` and check that the home page, Research,
   About, and the stylesheet load.

Every later push to `main` deploys automatically. Other branches get preview URLs.

### 3b. DNS baseline ("before"), read-only public lookup

Recorded Dec 13, 2026, about 9:35 PM ET, from public DNS:

| Name | Type | Value |
|---|---|---|
| roguecybersecurity.com | NS | alice.ns.cloudflare.com., justin.ns.cloudflare.com. |
| roguecybersecurity.com | MX | 10 mail.protonmail.ch. |
| roguecybersecurity.com | MX | 10 mailsec.protonmail.ch. |
| roguecybersecurity.com | TXT | `v=spf1 include:_spf.protonmail.ch ~all` |
| roguecybersecurity.com | TXT | `protonmail-verification=3f702718811e8a0cec2243c20c7efeebe52e6b0c` |
| _dmarc.roguecybersecurity.com | TXT | `v=DMARC1; p=quarantine` |
| roguecybersecurity.com | A / AAAA / CNAME | none |
| www.roguecybersecurity.com | A / AAAA / CNAME | none |

Before changing anything, also **export or screenshot** the zone in the dashboard:
**roguecybersecurity.com > DNS > Records**. Use **Import and Export > Export** if shown, or
take a screenshot of the full record list.

### 3c. Add custom domains

1. **Workers & Pages > rogue-cybersecurity-site > Custom domains > Set up a domain**.
2. Enter `roguecybersecurity.com` and click **Continue**. Cloudflare shows the DNS record
   it will create. Click **Activate domain**.
3. Repeat for `www.roguecybersecurity.com`.
4. Wait until both show **Active** and the certificate is issued (usually minutes).

**Why MX and TXT records are safe:** the zone is already on Cloudflare, so when you add a
custom domain Pages creates **one proxied CNAME** for that hostname, pointing at
`<project>.pages.dev`. At the zone apex a CNAME works through Cloudflare's CNAME
flattening. Pages only adds records for the hostnames you attach. It does not modify MX
records or TXT records (SPF, protonmail-verification, DMARC).

Because the baseline shows **no existing A, AAAA, or CNAME on the apex or www**, Pages
should not need to replace anything.

> **Warning:** if Pages reports that a record already exists on the apex or www, it will
> offer to replace **only that conflicting A/AAAA/CNAME web record**. Review it before
> accepting. **Never delete or edit the MX records or the SPF, protonmail-verification, or
> DMARC TXT records.** If anything unexpected is listed, stop and compare with the baseline.

Expected DNS after activation (in addition to the unchanged baseline records):

| Name | Type | Value | Proxy |
|---|---|---|---|
| roguecybersecurity.com | CNAME | rogue-cybersecurity-site.pages.dev | Proxied |
| www | CNAME | rogue-cybersecurity-site.pages.dev | Proxied |

### 3d. Redirect www to the apex

Use a **Redirect Rule**. Cloudflare Pages `_redirects` does **not** support
domain-level (hostname) redirects, so the www to apex redirect cannot be done in that
file. The repo's `_redirects` only holds comments and is reserved for future path redirects.

1. **roguecybersecurity.com > Rules > Overview > Create rule > Redirect Rule**.
2. Name: `www to apex`.
3. When incoming requests match: **Custom filter expression**, field **Hostname**,
   operator **equals**, value `www.roguecybersecurity.com`.
4. Then: URL redirect, type **Dynamic**, expression
   `concat("https://roguecybersecurity.com", http.request.uri.path)`, status code **301**,
   and tick **Preserve query string**.
5. Deploy.

`www` must stay attached as a Pages custom domain (proxied) so the rule runs on Cloudflare's edge.
On the free plan, Redirect Rules are available within the plan's rule limit.

### 3e. HTTPS and HSTS

- **SSL/TLS > Overview:** encryption mode **Full (strict)**.
- **SSL/TLS > Edge Certificates:** turn on **Always Use HTTPS**. Keep **Minimum TLS Version** at 1.2.
- **HSTS:** `_headers` already sends
  `Strict-Transport-Security: max-age=31536000; includeSubDomains` on site responses.
  Leave the dashboard HSTS setting (**SSL/TLS > Edge Certificates > HTTP Strict Transport
  Security (HSTS) > Enable HSTS**) **off for now**. Turn it on later only if you want it,
  starting with a short max-age. Cautions:
  - `includeSubDomains` makes browsers force HTTPS on **every** subdomain for the max-age
    period. Only enable it once every current and planned subdomain serves HTTPS.
  - Do **not** tick **Preload** or submit to the preload list. Removal is slow and affects all browsers.
  - Mail delivery (Proton Mail MX) is not affected by HSTS, which only applies to browsers.
- **Email records:** do not enable DNSSEC changes or touch Email Routing. The domain uses Proton Mail MX.

---

## 4. Files added and why

| File | What it does |
|---|---|
| `index.html`, `research.html`, `about.html` | Home, research index, and about pages (mission, principles, responsible disclosure). |
| `research/mcp-tool-poisoning-template.html` | Placeholder research-note layout, clearly labelled as a template and marked `noindex`. Contains no findings. |
| `404.html` | Friendly not-found page. Pages serves it with a 404 status for unknown paths. |
| `css/style.css` | One shared stylesheet: responsive layout, light/dark via `prefers-color-scheme`, visible focus styles, skip link. System fonts only. |
| `favicon.svg` | Simple shield icon. |
| `_headers` | For all paths: strict CSP (`default-src 'none'; script-src 'none'; style-src 'self'; img-src 'self'; ... frame-ancestors 'none'; upgrade-insecure-requests`), HSTS (1 year, includeSubDomains, no preload), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy` disabling camera, microphone, geolocation, payment, USB and similar, plus COOP, CORP, and `X-Permitted-Cross-Domain-Policies: none`. Also sets `text/plain` for `security.txt` and `noindex` for `research/_TEMPLATE.md`. |
| `_redirects` | Comments only, reserved for future path redirects. Pages `_redirects` cannot do hostname redirects, so www to apex uses a Redirect Rule (3d). |
| `robots.txt` | Allows all crawlers and points to the sitemap. |
| `sitemap.xml` | Lists `/`, `/research.html`, `/about.html`. |
| `.well-known/security.txt` | RFC 9116 file. **Contact is a TODO placeholder** (`mailto:TODO@roguecybersecurity.com`). Expires 2027-12-01. |
| `research/_TEMPLATE.md` | How to turn a sanitized draft into a page, with a sanitization checklist: strip victim and sensor IPs, internal hostnames, credentials, personal data, and honeypot/sensor fingerprints; keep defender-useful IOCs. |
| `README.md`, `DEPLOY.md` | Project overview and this checklist. |

Note: because Pages serves the repository root, `README.md`, `DEPLOY.md`, and
`research/_TEMPLATE.md` are publicly reachable by URL. They contain no secrets. Do not add any.

Local checks done: tidy found no HTML errors (only a false warning about `aria-current`,
which is valid ARIA); all internal links and fragments resolve; no inline styles, scripts,
or event handlers; sitemap parses; pages rendered in headless Chrome under the `_headers`
policy in light and dark, desktop and mobile, with no CSP violations or external requests.

---

## 5. Single next action

**Unzip `rogue-cybersecurity-site.zip` and push it to the empty repo with the git CLI
(section 2a and 2b):**

```bash
cd ~/rogue-cybersecurity-site
git init -b main && git add -A && git commit -m "Initial site: static research site for roguecybersecurity.com"
git remote add origin https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site.git
git push -u origin main
```

Before pushing, review the pages and decide the `security.txt` contact address (it can be
changed later). Under the Rogue change policy, publishing also goes through the recorded
test and approval gate.

---

## 6. Post-deploy verification

```bash
# Pages
curl -sI https://rogue-cybersecurity-site.pages.dev/ | head -1

# Custom domains and redirects
curl -sI https://roguecybersecurity.com/ | head -1                  # HTTP/2 200
curl -sI http://roguecybersecurity.com/ | grep -i '^location'       # https://roguecybersecurity.com/
curl -sI https://www.roguecybersecurity.com/ | grep -iE '^(HTTP|location)'   # 301 -> https://roguecybersecurity.com/ (after the Redirect Rule)
curl -sI https://roguecybersecurity.com/does-not-exist | head -1    # 404

# Security headers
curl -sI https://roguecybersecurity.com/ | grep -iE 'content-security-policy|strict-transport-security|x-content-type-options|x-frame-options|referrer-policy|permissions-policy'

# security.txt
curl -si https://roguecybersecurity.com/.well-known/security.txt | head -20

# DNS unchanged for mail
dig MX roguecybersecurity.com +short
#   expect: 10 mail.protonmail.ch.  and  10 mailsec.protonmail.ch.
dig TXT roguecybersecurity.com +short
#   expect: "v=spf1 include:_spf.protonmail.ch ~all" and "protonmail-verification=..."
dig TXT _dmarc.roguecybersecurity.com +short
#   expect: "v=DMARC1; p=quarantine"

# New web records
dig roguecybersecurity.com A +short
dig www.roguecybersecurity.com A +short
```

- [ ] Header check passes on https://securityheaders.com/?q=roguecybersecurity.com (expect grade A or A+).
- [ ] https://observatory.mozilla.org/ shows the CSP, HSTS, and other headers.
- [ ] SSL Labs (https://www.ssllabs.com/ssltest/analyze.html?d=roguecybersecurity.com) shows a valid certificate.
- [ ] Compare **DNS > Records** with the "before" export or screenshot: MX and TXT identical; only the two Pages CNAMEs added.
- [ ] Send a test email to an address on the domain and confirm it still arrives.
- [ ] Open the site in a browser, check the console for CSP errors, and check mobile layout and dark mode.
- [ ] Replace the `security.txt` TODO contact and update `Expires` before 2027-12-01.
