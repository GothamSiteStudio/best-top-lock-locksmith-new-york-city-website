# bestlocknyc.com

This domain is retired. Every page permanently redirects to the matching page on
[alphalockandsafe.com](https://alphalockandsafe.com/). Nothing else is served from here.

## How the redirects work

- **GitHub Pages (now):** each old URL is a small page with an instant meta refresh,
  a JavaScript fallback, and `rel=canonical` pointing at the new URL. Google treats an
  instant meta refresh as a permanent redirect. Unknown URLs get `404.html`, which
  sends visitors to https://alphalockandsafe.com/service-areas/.
- **Cloudflare Pages (later):** `_redirects` holds real HTTP 301s for the same map,
  plus a catch-all. Cloudflare applies it before the static files.
- **Cloudflare DNS in front of another host:** recreate the same map as a Bulk
  Redirect list or Redirect Rules, with "preserve query string" on.

After a server-side 301 is live, use Google Search Console's Change of Address tool
for this property, pointing at alphalockandsafe.com. Keep the domain registered and
the redirects in place for at least a year.

## Redirect map

| Old path | New URL |
|---|---|
| `/` | https://alphalockandsafe.com/service-areas/ |
| `/services/` | https://alphalockandsafe.com/services/ |
| `/services/emergency-locksmith-nyc/` | https://alphalockandsafe.com/services/residential/residential-emergency-locksmith-service/ |
| `/services/residential-locksmith-nyc/` | https://alphalockandsafe.com/services/residential/ |
| `/services/commercial-locksmith-nyc/` | https://alphalockandsafe.com/commercial-locksmith-services-in-nyc-enhancing-security/ |
| `/services/automotive-locksmith-nyc/` | https://alphalockandsafe.com/services/automotive/ |
| `/services/top-lock-installation-nyc/` | https://alphalockandsafe.com/services/residential/residential-lock-installation-amp-repair-service/ |
| `/services/lock-change-nyc/` | https://alphalockandsafe.com/services/residential/residential-lock-change-service/ |
| `/services/smart-lock-installation-nyc/` | https://alphalockandsafe.com/services/residential/residential-smart-lock-installation-service/ |
| `/services/high-security-locks-nyc/` | https://alphalockandsafe.com/services/residential/high-security-lock-upgrades-service/ |
| `/areas/` | https://alphalockandsafe.com/service-areas/ |
| `/areas/manhattan-locksmith/` | https://alphalockandsafe.com/service-areas/manhattan/ |
| `/areas/brooklyn-locksmith/` | https://alphalockandsafe.com/service-areas/brooklyn/ |
| `/areas/queens-locksmith/` | https://alphalockandsafe.com/service-areas/queens/ |
| `/areas/bronx-locksmith/` | https://alphalockandsafe.com/service-areas/bronx/ |
| `/areas/staten-island-locksmith/` | https://alphalockandsafe.com/service-areas/ |
| `/pricing/` | https://alphalockandsafe.com/prices/ |
| `/reviews/` | https://alphalockandsafe.com/why-trust-us/ |
| `/blog/` | https://alphalockandsafe.com/blog/ |
| `/contact/` | https://alphalockandsafe.com/contact-us/ |
| `/privacy-policy/` | https://alphalockandsafe.com/privacy-policy/ |
| `/terms-of-service/` | https://alphalockandsafe.com/terms-of-service/ |
| `/sitemap/` | https://alphalockandsafe.com/sitemap/ |
| `/receipt-template.html` | https://alphalockandsafe.com/ |
| anything else | https://alphalockandsafe.com/service-areas/ |
