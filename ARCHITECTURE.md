# Architecture, Security & SEO — Moveluex DMC

## Technical Stack

- **Frontend:** Semantic HTML5, modular CSS3 (custom design tokens), and zero-dependency Vanilla JavaScript (`defer`).
- **Media Optimization:** Responsive WebP imagery with lazy loading on below-the-fold assets and eager high-priority loading on the hero visual. All four fleet vehicle cards pair matching exterior photography with pure black leather interior cabin views.
- **Hosting & Forms:** Static deployment on **Netlify** with **Netlify Forms** (`moveluex-quote`), honeypot bot filtering, direct `mailto:` fallback, and dynamic WhatsApp URL builder.

## Security Hardening

Configured via `netlify.toml` and RFC 9116 metadata:

- **Content Security Policy (`CSP`):** Strict `script-src 'self'` with **zero inline executable JavaScript** (`init.js` and `main.js` are external files).
- **HTTP Security Headers:** `Strict-Transport-Security` (HSTS), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `Permissions-Policy`.
- **Vulnerability Contact:** `.well-known/security.txt` (RFC 9116 compliant).
- **External Links:** All external links enforce `rel="noopener noreferrer"`.

## SEO & Structured Data

- **JSON-LD (`@graph`):**
  - `TravelAgency` & `LimousineService` organization node with `PostalAddress` (`Via Manara 7, Milano 20122, IT`), telephone, email, service catalog, area served, and `sameAs` links (Instagram, TikTok, LinkedIn, Snapchat).
  - `WebSite` node with `creator` attribution to **Minova Enterprise** (`https://minovaenterprise.com`) — kept strictly in metadata/code with zero visible footer credit.
  - `FAQPage` schema for rich search snippets.
- **Discoverability:**
  - Complete Open Graph & Twitter Card metadata with `1200×630` preview banner.
  - `sitemap.xml` covering the home page, legal pages, 4 route landing pages, and WebP image sitemap entries.
  - `robots.txt` and `site.webmanifest`.

## Repository Separation

- **Private Repository (`MinaYasser/moveluex`):** Complete production source code, optimized WebP assets, Netlify configuration, and social brand kit.
- **Public Documentation Repository (`MinaYasser/moveluex-docs`):** Documentation, feature matrix, architecture overview, and UI screenshots only (no source code).
