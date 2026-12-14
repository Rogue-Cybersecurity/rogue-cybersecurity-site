# Deploy checklist: roguecybersecurity.com on Cloudflare Pages

Owner: Chris (Csec). Everything below is done by the owner. No bot holds GitHub or
Cloudflare credentials, and nothing here has been pushed, deployed, or changed in DNS.

Target repository: **https://github.com/Rogue-Cybersecurity/rogue-cybersecurity-site**
(public, default branch `main`).

---

## 1. Site structure and purpose

```
rogue-cybersecurity-site/
├── public/                    Published site: the Pages build output directory
│   ├── index.html             Home: what the project is, MCP tool-poisoning focus, latest notes
│   ├── research.html          Research notes index
│   ├── about.html             Mission, principles, responsible disclosure stance
│   ├── 404.html               Not-found page (Cloudflare Pages serves it automatically)
│   ├── favicon.svg            Site icon
│   ├── css/
│   │   └── style.css          Single shared stylesheet, light and dark via prefers-color-scheme
│   ├── research/
│   │   └── mcp-tool-poisoning-template.html   Placeholder note layout (labelled template, noindex)
│   ├── .well-known/
│   │   └── security.txt       RFC 9116 security contact (placeholder marked TODO)
│   ├── _headers               Security headers
│   ├── _redirects             Reserved for path redirects (www -> apex uses a Redirect Rule)
│   ├── robots.txt
│   └── sitemap.xml
├── research/
│   └── _TEMPLATE.md           Contributor guide: publishing + sanitization checklist (not published)
├── .gitignore
├── README.md
└── DEPLOY.md                  This checklist
```

Only `public/` is published. `README.md`, `DEPLOY.md`, and `research/_TEMPLATE.md` stay at the
repository root so Cloudflare Pages does not serve them (see section 4).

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
- Protect `main`: require pull requests, and block force-pushes and branch deletion. A ruleset
  doing this was added on Dec 13, 2026 (it requires no approvals, so the owner can merge their
  own pull requests). Changes reach `main` only through a pull request.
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
   - **Build output directory:** `public` (only the site files; keeps `README.md`, `DEPLOY.md`, and
     `research/_TEMPLATE.md` out of the published site)
   - Root directory, environment variables: leave default or empty. None are needed.
6. Click **Save and Deploy**. Wait for the deployment to succeed, then open
   `https://rogue-cybersecurity-site.pages.dev` and check that the home page, Research,
   About, and the stylesheet load.

Every later change merged to `main` deploys automatically. By default, other branches and pull
requests get public preview URLs; turn that off before or right after the first deploy
(section 3a-2).

### 3a-2. Preview deployments (do this before or right after the first deploy)

By default, Cloudflare Pages builds a preview deployment for every branch and pull request
that is not `main`, and those preview URLs (`<hash>.rogue-cybersecurity-site.pages.dev` and the
branch alias `<branch>.rogue-cybersecurity-site.pages.dev`) are **public**. Because this
repository is public and changes go through pull-request branches, a draft that has not been
through sanitization review could be published at a preview URL. The `_headers` rules apply on
pages.dev too, but they do not stop anyone from viewing the content.

**Recommended: turn preview deployments off (production branch only).**

1. **Workers & Pages > rogue-cybersecurity-site > Settings > Build > Branch control**.
2. Under **Preview branch control**, select **None** ("Turns off automatic builds for all
   preview branches").
3. Leave **Production branch control** as it is: production branch `main`, with automatic
   production deployments enabled.
4. Click **Save**.
5. Check: push a commit to a pull-request branch and confirm that the project's
   **Deployments** list shows no new preview deployment for it.

With **None**, only merges to `main` are deployed. Review changes on a local copy instead
(`python3 -m http.server 8080 --directory public`).

**Alternative, if previews are wanted later: protect them with Cloudflare Access.**

1. **Workers & Pages > rogue-cybersecurity-site > Settings > General > Enable access policy**.
2. In **Zero Trust > Access > Applications**, open the Pages application that was created and
   set its policy to allow only the owner's login.
3. Note the limit: this protects preview URLs only. It does **not** protect the production
   `rogue-cybersecurity-site.pages.dev` hostname or the custom domains. That is fine here, because
   production is meant to be public.

**Rule regardless of the setting:** only reviewed, approved content is committed to any
branch of this public repository. Unreviewed drafts stay outside the repository.

**Production pages.dev hostname:** `rogue-cybersecurity-site.pages.dev` stays reachable after the
custom domains are attached and serves the same public site, so it is a duplicate rather than
a leak. If you want search engines to skip it, you can add a host-specific rule to
`public/_headers` later (optional, not done here):

```
https://rogue-cybersecurity-site.pages.dev/*
  X-Robots-Tag: noindex
```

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
| **PENDING owner dashboard check** | | The www row above is **superseded**. See the re-check below. The real record list, proxy states, and origins can only be confirmed in the Cloudflare dashboard. |

**Re-check: PENDING owner dashboard check.** Later read-only public lookups no longer match
the www row above. Public DNS-over-HTTPS (cloudflare-dns.com), Dec 13, 2026, 10:00 PM ET:

| Name | Type | Public answer (10:00 PM ET) |
|---|---|---|
| roguecybersecurity.com | A / AAAA / CNAME | none |
| www.roguecybersecurity.com | A | 104.21.16.1, 104.21.32.1 (Cloudflare proxy addresses) |
| www.roguecybersecurity.com | AAAA | 2606:4700:3030::6815:1001, 2606:4700:3030::6815:2001 (Cloudflare proxy addresses) |
| *.roguecybersecurity.com | A / AAAA | same Cloudflare proxy addresses as www |
| mail.roguecybersecurity.com | A / AAAA | same Cloudflare proxy addresses as www |
| roguecybersecurity.com | CAA | none |
| roguecybersecurity.com | DS | present (DNSSEC enabled; answers AD=true) |
| rogue-cybersecurity-site.pages.dev | A / AAAA / CNAME | NXDOMAIN |

NS, MX, SPF, protonmail-verification, and DMARC were unchanged from the table above.
Public DNS shows that www and other subdomains resolve through Cloudflare's proxy. It does
**not** show which records exist in the dashboard, whether they are a wildcard record or
separate records, what they point to, or what they serve. **PENDING owner dashboard check:**
before adding custom domains, the owner exports or screenshots **DNS > Records**, identifies
any www, wildcard, or `mail` web records and their purpose, and this baseline is then updated
with the confirmed state.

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

The apex has no existing A, AAAA, or CNAME in public DNS, so Pages should not need to
replace anything there. For **www**, public DNS shows Cloudflare proxy addresses (see the
PENDING owner dashboard check in 3b), so www may already have a record or be covered by a
wildcard. Do not assume Pages has nothing to replace on www: review any conflict prompt, and
do not attach www until the owner has checked the dashboard.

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
- **HSTS:** the effective HSTS policy comes from the repository, not the dashboard.
  `public/_headers` sends `Strict-Transport-Security: max-age=31536000` on every site response,
  so HSTS is **on** for browsers that visit the site whatever the dashboard setting says.
  The header deliberately does **not** include `includeSubDomains`, because public DNS shows
  other subdomains (a wildcard and `mail.`) resolving through Cloudflare and their HTTPS
  readiness has not been confirmed.
  - Leave the dashboard HSTS setting (**SSL/TLS > Edge Certificates > HTTP Strict Transport
    Security (HSTS) > Enable HSTS**) **off**. If it were turned on, it would add a second HSTS
    policy at the edge, and its `includeSubDomains` option would apply to every subdomain.
  - Add `includeSubDomains` to `public/_headers` later only after confirming that every existing
    subdomain that serves HTTP, wildcard names included, works over HTTPS.
  - Do **not** enable **Preload** or submit to the preload list. Removal is slow and affects all browsers.
  - Mail delivery (Proton Mail MX) is not affected by HSTS, which only applies to browsers.
- **DNSSEC:** DNSSEC is already enabled for this zone (a DS record is published, and public
  answers are marked authenticated). **Leave it enabled and unchanged.** There is nothing to
  turn on for the web deploy. DNSSEC is separate from mail: it signs DNS answers and does not
  change the Proton Mail MX, SPF, or DMARC records. Do not disable it. Disabling DNSSEC, or
  moving DNS away from Cloudflare, would need the DS record at the registrar to be removed
  first, or lookups could fail.
- **Email records:** do not change Email Routing or any mail records. The domain uses Proton Mail MX.

### 3f. CAA records (plan only; the owner applies it, optional but recommended)

The zone currently publishes no CAA records, so any publicly trusted certificate authority
(CA) may issue certificates for the domain. CAA records limit issuance to named CAs. They are
defence in depth and do not affect mail.

Cloudflare's documentation (SSL/TLS > Reference > Certificate authorities, and SSL/TLS >
Edge certificates > Add CAA records, checked Dec 13, 2026) lists these CAA values for the
CAs Cloudflare uses:

| CA | CAA value | Used for |
|---|---|---|
| Let's Encrypt | `letsencrypt.org` | Universal SSL |
| Google Trust Services | `pki.goog` | Universal SSL |
| SSL.com | `ssl.com` | Universal SSL |
| Sectigo | `sectigo.com` | Backup certificates |

DigiCert is not on Cloudflare's current list, so it is not included. Cloudflare notes that
the list "is not exhaustive, and other CAs might be added or removed for operational
reasons", and that when Universal SSL is active and any CAA record is added, Cloudflare adds
the CAA records it needs automatically. Those automatic records do not appear in the
dashboard but are visible with `dig`. Re-check the docs before applying.

Proposed records (owner applies, after the Pages deploy is stable):

| Name | Type | Flags | Tag | Value |
|---|---|---|---|---|
| roguecybersecurity.com | CAA | 0 | issue | `letsencrypt.org` |
| roguecybersecurity.com | CAA | 0 | issue | `pki.goog` |
| roguecybersecurity.com | CAA | 0 | issue | `ssl.com` |
| roguecybersecurity.com | CAA | 0 | issue | `sectigo.com` |
| roguecybersecurity.com | CAA | 0 | issuewild | `letsencrypt.org` |
| roguecybersecurity.com | CAA | 0 | issuewild | `pki.goog` |
| roguecybersecurity.com | CAA | 0 | issuewild | `ssl.com` |
| roguecybersecurity.com | CAA | 0 | issuewild | `sectigo.com` |
| roguecybersecurity.com | CAA | 0 | iodef | `mailto:<address chosen by owner>` (optional) |

Steps:

1. **roguecybersecurity.com > DNS > Records > Add record**, Type **CAA**, Name `roguecybersecurity.com`,
   Tag **Only allow specific hostnames**, CA domain name as in the table. Repeat for each row.
2. Add the `issuewild` rows (Tag **Only allow wildcards**) as well, because public DNS shows a
   wildcard name resolving through Cloudflare. If any `issuewild` record exists, it controls
   wildcard certificates.
3. Optional: add the `iodef` row (Tag **Send violation reports to URL**) with a reporting
   address the owner chooses and monitors.
4. Verify with a public lookup (`dig roguecybersecurity.com CAA +short`), then confirm the site
   still loads over HTTPS after the next certificate renewal. If a certificate fails to
   renew, remove the CAA records and re-check Cloudflare's list.
5. Do not change MX, SPF, DMARC, or other TXT records while doing this.

### 3g. Cloudflare account hardening

- Turn on **two-factor authentication** for the Cloudflare account (**My Profile >
  Authentication**). A hardware security key or passkey is preferred over an authenticator app.
  Store the backup codes somewhere safe, outside the account.
- Keep account membership limited to the owner.
- **API tokens:** Git-connected Pages does not need an API token, so do not create one. If a
  token is ever needed, give it the least privilege: **Account > Cloudflare Pages > Edit**,
  scoped to this one account only, with **no Zone DNS edit** permission, a short expiry, and
  an IP restriction if practical. Revoke it when it is no longer needed. Never store a token
  in this repository.
- Review the Cloudflare audit log (**Manage Account > Audit Log**) after changes.


---

## 4. Files added and why

| File | What it does |
|---|---|
| `public/index.html`, `public/research.html`, `public/about.html` | Home, research index, and about pages (mission, principles, responsible disclosure). |
| `public/research/mcp-tool-poisoning-template.html` | Placeholder research-note layout, clearly labelled as a template and marked `noindex`. Contains no findings. |
| `public/404.html` | Friendly not-found page. Pages serves it with a 404 status for unknown paths. Its asset and navigation links are root-relative so it works at any missing path. |
| `public/css/style.css` | One shared stylesheet: responsive layout, light/dark via `prefers-color-scheme`, visible focus styles, skip link. System fonts only. |
| `public/favicon.svg` | Simple shield icon. |
| `public/_headers` | For all paths: strict CSP (`default-src 'none'; script-src 'none'; style-src 'self'; img-src 'self'; ... frame-ancestors 'none'; upgrade-insecure-requests`), HSTS (1 year, no includeSubDomains, no preload), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy` disabling camera, microphone, geolocation, payment, USB and similar, plus COOP, CORP, and `X-Permitted-Cross-Domain-Policies: none`. Also sets `text/plain` for `security.txt`. |
| `public/_redirects` | Comments only, reserved for future path redirects. Pages `_redirects` cannot do hostname redirects, so www to apex uses a Redirect Rule (3d). |
| `public/robots.txt` | Allows all crawlers and points to the sitemap. |
| `public/sitemap.xml` | Lists `/`, `/research.html`, `/about.html`. |
| `public/.well-known/security.txt` | RFC 9116 file. **Contact is a TODO placeholder** (`mailto:TODO@roguecybersecurity.com`). Expires 2027-12-01. |
| `research/_TEMPLATE.md` | Contributor guide (repository root, not published): how to turn a sanitized draft into a page, with a sanitization checklist: strip victim and sensor IPs, internal hostnames, credentials, personal data, and honeypot/sensor fingerprints; keep defender-useful IOCs. |
| `README.md`, `DEPLOY.md` | Project overview and this checklist. |

Note: the Pages build output directory is `public/`, so `README.md`, `DEPLOY.md`, and
`research/_TEMPLATE.md` are not served by the website. They are still visible in this public
GitHub repository and contain no secrets. Do not add any.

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

The initial push is done. Before the Cloudflare Pages deploy, decide the `security.txt`
contact address (still a TODO) and complete the owner dashboard check of DNS (section 3b). Under the Rogue change policy, publishing also goes through the recorded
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
curl -s  https://roguecybersecurity.com/research/nope/deep | grep stylesheet   # 404 page references /css/style.css
for f in README.md DEPLOY.md research/_TEMPLATE.md; do curl -s -o /dev/null -w "$f %{http_code}\n" https://roguecybersecurity.com/$f; done   # expect 404 for each

# Security headers
curl -sI https://roguecybersecurity.com/ | grep -iE 'content-security-policy|strict-transport-security|x-content-type-options|x-frame-options|referrer-policy|permissions-policy'
#   expect strict-transport-security: max-age=31536000   (no includeSubDomains)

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
dig roguecybersecurity.com CAA +short    # only after the optional CAA records in 3f are added
```

- [ ] Header check passes on https://securityheaders.com/?q=roguecybersecurity.com (expect grade A or A+).
- [ ] https://observatory.mozilla.org/ shows the CSP, HSTS, and other headers.
- [ ] SSL Labs (https://www.ssllabs.com/ssltest/analyze.html?d=roguecybersecurity.com) shows a valid certificate.
- [ ] Compare **DNS > Records** with the "before" export or screenshot: MX and TXT identical; the only web-record changes are the Pages CNAMEs for the apex and www (www depends on the pending dashboard check in 3b).
- [ ] Send a test email to an address on the domain and confirm it still arrives.
- [ ] Open the site in a browser, check the console for CSP errors, and check mobile layout and dark mode.
- [ ] Confirm preview deployments are set to **None** (section 3a-2).
- [ ] Replace the `security.txt` TODO contact (before release) and update `Expires` before 2027-12-01.
