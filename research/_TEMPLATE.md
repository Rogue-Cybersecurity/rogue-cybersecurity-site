# Research note publishing template and sanitization checklist

> Internal working document. It is **not** linked from the site. Because Cloudflare Pages
> serves the repository root, this file is still reachable by URL. Keep it free of
> sensitive content.

Use this when turning a sanitized research draft into a public page.

## 1. Start from a sanitized draft

Only start from output that the research process has already sanitized. If a draft
still contains raw logs, stop and send it back.

## 2. Sanitization checklist

Remove or replace:

- [ ] IP addresses of victims, targets, or third parties that are not attacker infrastructure.
- [ ] IP addresses, hostnames, or domains of our own sensors or any related infrastructure.
- [ ] Internal hostnames, usernames, file paths, container or instance IDs, and cloud account identifiers.
- [ ] Credentials of any kind: passwords, API keys, tokens, cookies, private keys, connection strings. This includes credentials that attackers submitted.
- [ ] Personal data: names, email addresses, phone numbers, or anything that identifies a person or organisation that did not attack anyone.
- [ ] Honeypot or sensor fingerprints: banners, version strings unique to our deployment, persona or bait text, response timing patterns, TLS certificate details, deployment paths, or configuration quirks that would let someone recognise or enumerate the sensors.
- [ ] Anything that links the research sensors to the public site or to the author personally.
- [ ] Live attacker infrastructure details where publishing them could cause harm (for example, exposing a victim's data hosted there).
- [ ] Tracking parameters or unique tokens embedded in URLs or payloads.

Keep, when safe and useful for defenders:

- [ ] Attacker techniques, tooling patterns, and sequences of behaviour.
- [ ] Indicators of compromise that help detection (attacker IPs, domains, hashes, user agents, payload markers), defanged in prose.
- [ ] Detection logic and hardening guidance.
- [ ] Public references.

## 3. Accuracy and attribution check

- [ ] Every claim is supported by the evidence. No invented findings, statistics, or quotes.
- [ ] Placeholders are clearly labelled and removed before publishing.
- [ ] TLP marking is appropriate for public release (TLP:CLEAR).
- [ ] No employer, client, or other organisational affiliation is mentioned.
- [ ] Coordinated disclosure obligations are met for any vulnerability described.

## 4. Build the page

1. Copy `research/mcp-tool-poisoning-template.html` to `research/<yyyy-mm-dd>-<short-slug>.html`.
2. Remove the placeholder notice, the `noindex` robots meta tag, and every bracketed placeholder.
3. Fill in the title, dates, summary, observations, indicators, guidance, and references.
4. Add the page to `research.html` (newest first) and to the "Latest notes" list on `index.html`.
5. Add the page URL to `sitemap.xml`.
6. Use only classes from `css/style.css`. Do not add inline `style=""` attributes, `<style>` blocks, `<script>`, or event handler attributes. The Content-Security-Policy in `_headers` blocks them.
7. Do not load external fonts, scripts, images, or embeds.

## 5. Review and approval

- [ ] Sanitization review completed by someone other than the author where possible.
- [ ] Independent security test of the site change recorded (headers, links, no secrets).
- [ ] Change record and release gate signed off.
- [ ] Owner approval recorded before publishing.

## 6. Local check before pushing

```bash
python3 -m http.server 8080   # from the repo root, then open http://localhost:8080/
```
