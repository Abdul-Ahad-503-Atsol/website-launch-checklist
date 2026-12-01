---
name: website-launch-checklist
description: Audit, build, or redesign a website against a complete launch checklist covering SEO, AEO, GEO, AIO, schema/JSON-LD, FAQs, llms.txt, robots.txt, sitemap, indexability, Core Web Vitals speed, accessibility, security, analytics, and redesign migration. Use this skill whenever the user is creating a website from scratch, redesigning or migrating an existing one, preparing a site for launch, auditing a site's SEO or AI visibility, or asks "what am I missing on this site", "is this ready to launch", "check my site", "generate robots/sitemap/schema/llms.txt", or "SEO checklist", even if they don't say the word "checklist".
---

# Website Launch Checklist

Work through a complete, repeatable checklist for any website project (new build, redesign, or audit), then generate whatever is missing.

## Workflow

1. **Gather context** (ask only for what you can't infer):
   - Site URL or the codebase/files
   - Project type: new build, redesign, or audit-only
   - Stack (Next.js, React SPA, WordPress, Shopify, static HTML...)
   - Business type (local business, SaaS, e-commerce, blog/publisher, portfolio) because it decides which schema types apply
   - Languages/regions (decides `hreflang`)

2. **Pick the scope.** Read `references/checklist.md`. Skip sections that don't apply (e.g. `ads.txt` with no ads, `hreflang` for single-language sites, Product schema for non-commerce) and say what you skipped and why.

3. **Check each item** against the real site or code. Use web_fetch / view / bash to verify instead of guessing:
   - Fetch `/robots.txt`, `/sitemap.xml`, `/llms.txt`, and the homepage HTML
   - Check rendered HTML for title, meta, canonical, H1, JSON-LD, OG tags
   - Check headers for HSTS, CSP, caching, compression where possible
   - In a codebase, grep for metadata, `noindex`, schema, and `next/image` usage

4. **Report status** per item as one of: Pass, Fail, Partial, N/A, Can't verify. Never mark Pass without evidence. For "Can't verify" (e.g. real Core Web Vitals), say which tool the user should run (PageSpeed Insights, Search Console).

5. **Prioritize fixes**: Critical (blocks indexing or ranking, e.g. noindex, broken canonicals, content only in client-side JS) → High (missing titles/metas, schema, sitemap, speed) → Medium → Nice-to-have.

6. **Generate the missing pieces** using `assets/` templates and `references/stack-notes.md`: robots.txt, sitemap, llms.txt, JSON-LD, FAQ content, metadata code. Fill templates with the real brand details; never leave placeholder values in delivered files.

7. **Deliver**: a status report grouped by checklist section with a short prioritized fix list. If the user wants a file, produce it in the format they name (PDF, docx, xlsx, or markdown).

## Rules that prevent bad output

- **Schema must match visible content.** Never add FAQ, review, rating, or price markup for content that isn't on the page.
- **Be honest about unproven items.** `llms.txt` is optional and no major AI provider has confirmed using it. `FAQPage` rich results are heavily restricted by Google, though the markup still helps machine readability. Present these as low-cost extras, not ranking guarantees.
- **AEO/GEO/AIO are mostly good content structure**: direct answers, question headings, clear entities, credible sources, and text that's readable without JS. Don't invent "tricks".
- **Redesigns are different**: always protect existing rankings first (URL map, 301s, preserved content, baseline metrics). See section 12 of the checklist.
- **AI crawler rules are the owner's decision.** Ask whether they want to allow or block GPTBot, ClaudeBot, PerplexityBot, Google-Extended, and CCBot before writing robots.txt. Default suggestion: allow, for visibility.
- Crawler names, Core Web Vitals thresholds, and search features change. If something looks outdated, verify with a quick web search before asserting it.

## Reference files

- `references/checklist.md` : the full checklist (13 sections). Read this first.
- `references/stack-notes.md` : how to implement items in Next.js (App Router), plain React/Vite, WordPress, and static sites.
- `assets/robots.txt` : starter robots.txt with AI crawler section
- `assets/llms.txt` : starter llms.txt
- `assets/jsonld-templates.md` : JSON-LD for Organization, WebSite, LocalBusiness, BreadcrumbList, Article, FAQPage, Product, Service
- `assets/status-report-template.md` : format for the final audit report
