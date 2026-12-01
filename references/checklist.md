# Website Launch Checklist

## Contents
1. Crawl & Index Basics
2. On-Page SEO
3. Social & Sharing
4. Structured Data (Schema)
5. AEO / GEO / AIO
6. Performance & Core Web Vitals
7. Mobile & UX
8. Accessibility
9. Security & Trust
10. Analytics & Monitoring
11. Standard Files
12. Redesign-Only Extras
13. Final Pre-Launch Pass

## 1. Crawl & Index Basics
- [ ] `robots.txt` at root, allows important pages and links to the sitemap
- [ ] AI crawler rules decided in `robots.txt` (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot): allow for visibility, block if you don't want training use
- [ ] `sitemap.xml` with only indexable, canonical, 200-status URLs and accurate `lastmod`
- [ ] Sitemap submitted in Google Search Console and Bing Webmaster Tools
- [ ] No accidental `noindex` or `X-Robots-Tag` left over from staging
- [ ] Staging/dev blocked (password or noindex), live site is not
- [ ] Self-referencing canonical on every page
- [ ] One domain version only: HTTPS, www vs non-www, trailing slash all 301 to one URL
- [ ] Custom 404 page returning a real 404 status (no soft 404s)
- [ ] No orphan pages; every important page reachable within 3 clicks
- [ ] Pagination, filters, and parameter URLs handled (canonical or noindex)
- [ ] Key content is in the rendered HTML (SSR/SSG), not only client-side JS

## 2. On-Page SEO
- [ ] Unique `<title>` per page (about 50-60 chars, primary keyword near the front)
- [ ] Unique meta description per page (about 140-160 chars, written to earn the click)
- [ ] One `<h1>` per page, logical H2/H3 hierarchy
- [ ] Clean, short, lowercase, hyphenated URLs
- [ ] Descriptive internal links (no "click here")
- [ ] Breadcrumbs, visible and in schema
- [ ] Image `alt` text on meaningful images, descriptive file names
- [ ] Keyword mapping: one primary intent per page, no cannibalization
- [ ] Content matches search intent; no thin or duplicate pages
- [ ] `lang` attribute on `<html>`, plus `hreflang` if multilingual

## 3. Social & Sharing
- [ ] Open Graph: `og:title`, `og:description`, `og:image` (1200x630), `og:url`, `og:type`
- [ ] Twitter/X card tags
- [ ] Favicon set: `.ico`, SVG, Apple touch icon, `site.webmanifest`
- [ ] `theme-color` meta tag

## 4. Structured Data (Schema)
- [ ] `Organization` (name, logo, `sameAs` social profiles, contact)
- [ ] `WebSite` (with `SearchAction` if site search exists)
- [ ] `LocalBusiness` if relevant (NAP, hours, geo)
- [ ] `BreadcrumbList`
- [ ] `Article` / `BlogPosting` (author, `datePublished`, `dateModified`, image)
- [ ] `Product` / `Offer` / `Review` (e-commerce)
- [ ] `Service`, `Person` (author pages), `VideoObject`, `Event` where applicable
- [ ] `FAQPage` on pages with real FAQs
- [ ] Validated in Google Rich Results Test and Schema.org validator
- [ ] Schema matches visible content exactly
- [ ] `@id` used to connect entities to each other

## 5. AEO / GEO / AIO
- [ ] Each page opens with a direct 40-60 word answer to its main question
- [ ] Question-style headings ("What is...", "How much does...")
- [ ] Visible FAQ section on key pages (6-10 real questions, concise answers)
- [ ] Lists, tables, and steps for scannable, quotable content
- [ ] Original data, stats, and examples
- [ ] Author bylines with bios and credentials (E-E-A-T)
- [ ] Visible "last updated" dates, with real updates
- [ ] About, Contact, Privacy, Terms pages with real company details
- [ ] Consistent brand/entity info across site, Google Business Profile, LinkedIn, directories
- [ ] Citations/links to credible sources
- [ ] Third-party brand mentions and listings (directories, review sites, Wikidata if eligible)
- [ ] Content readable without JS (AI crawlers often don't render JS)
- [ ] `llms.txt` at root (optional; no major AI provider has confirmed using it)
- [ ] Test brand and key queries in ChatGPT, Perplexity, Gemini, Google AI Overviews

## 6. Performance & Core Web Vitals
- [ ] LCP under 2.5s, INP under 200ms, CLS under 0.1
- [ ] Images in WebP/AVIF, correctly sized, `width` and `height` set
- [ ] Lazy-load below-the-fold images, never the LCP image
- [ ] Preload the LCP image and critical fonts
- [ ] Fonts: `font-display: swap`, subset, self-hosted if possible
- [ ] Code splitting, tree shaking, unused JS/CSS removed
- [ ] Third-party scripts deferred or delayed
- [ ] Gzip or Brotli compression
- [ ] Caching headers and a CDN
- [ ] HTTP/2 or HTTP/3
- [ ] No layout shift from banners, ads, or late embeds
- [ ] Tested on mobile and throttled network (PageSpeed Insights, Lighthouse, WebPageTest)

## 7. Mobile & UX
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] Responsive at all breakpoints
- [ ] Tap targets at least 44px; text readable without zooming
- [ ] No intrusive popups or interstitials
- [ ] Clear navigation, visible CTAs, working search if needed
- [ ] Forms validated, with success and error states

## 8. Accessibility
- [ ] Semantic HTML (`header`, `nav`, `main`, `footer`, `button`)
- [ ] Color contrast meets WCAG AA
- [ ] Full keyboard navigation with visible focus states
- [ ] Labels on all form inputs
- [ ] ARIA only where semantic HTML isn't enough
- [ ] "Skip to content" link
- [ ] `prefers-reduced-motion` respected
- [ ] Tested with Lighthouse, axe, and a screen reader spot-check

## 9. Security & Trust
- [ ] HTTPS everywhere, no mixed content, auto-renewing certificate
- [ ] HSTS header
- [ ] Security headers: CSP, X-Content-Type-Options, X-Frame-Options or `frame-ancestors`, Referrer-Policy
- [ ] `/.well-known/security.txt`
- [ ] Cookie consent and privacy policy (GDPR/CCPA as applicable)
- [ ] Form spam protection (honeypot, reCAPTCHA, Turnstile), rate limiting on APIs
- [ ] Env variables and API keys not exposed in client code

## 10. Analytics & Monitoring
- [ ] Google Search Console and Bing Webmaster Tools verified
- [ ] GA4 (or alternative) installed, key events and conversions tracked
- [ ] Google Tag Manager, if used
- [ ] Google Business Profile claimed (local businesses)
- [ ] Uptime monitoring and error tracking (Sentry or similar)
- [ ] Baseline metrics recorded before a redesign (rankings, traffic, top pages)

## 11. Standard Files
- [ ] `robots.txt`
- [ ] `sitemap.xml`
- [ ] `llms.txt` (optional)
- [ ] `favicon.ico`, `site.webmanifest`, icons
- [ ] `humans.txt` (optional)
- [ ] `security.txt`
- [ ] `ads.txt` (only if running ads)
- [ ] `404.html` / custom error page
- [ ] Redirect config for your stack (`.htaccess`, `_redirects`, `next.config.js`, `vercel.json`)

## 12. Redesign-Only Extras
- [ ] Crawl the old site and export all URLs, titles, metas
- [ ] Preserve or improve existing high-ranking content
- [ ] 301 map covers every old URL with traffic or backlinks (one hop)
- [ ] Keep URLs unchanged where possible
- [ ] Re-submit sitemap after launch
- [ ] Monitor Search Console for crawl errors, coverage drops, and 404s for 2-4 weeks
- [ ] Update external profiles and backlinks pointing to old URLs

## 13. Final Pre-Launch Pass
- [ ] Remove `noindex`, staging `robots.txt` rules, and placeholder text
- [ ] Crawl the finished site (Screaming Frog or similar) for broken links, redirect chains, missing metadata
- [ ] Test all forms, links, and CTAs
- [ ] Cross-browser check (Chrome, Safari, Firefox, Edge)
- [ ] Run Lighthouse on key templates (home, blog, product, contact)
