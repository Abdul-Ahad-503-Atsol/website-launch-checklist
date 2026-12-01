# Stack Notes: how to implement checklist items

## Contents
- Next.js (App Router)
- React SPA (Vite / CRA)
- WordPress
- Static HTML / other

## Next.js (App Router)

**Metadata**: export `metadata` or `generateMetadata` from `layout.tsx` / `page.tsx`.
```ts
export const metadata = {
  metadataBase: new URL('https://example.com'),
  title: { default: 'Brand | Tagline', template: '%s | Brand' },
  description: '...',
  alternates: { canonical: '/' },
  openGraph: { title: '...', description: '...', url: '/', images: ['/og.png'], type: 'website' },
  twitter: { card: 'summary_large_image' },
};
```
For dynamic routes, use `generateMetadata({ params })` and set `alternates.canonical` per page.

**robots / sitemap**: create `app/robots.ts` and `app/sitemap.ts`.
```ts
// app/robots.ts
export default function robots() {
  return {
    rules: [{ userAgent: '*', allow: '/', disallow: ['/api/', '/admin/'] }],
    sitemap: 'https://example.com/sitemap.xml',
  };
}
// app/sitemap.ts
export default async function sitemap() {
  return [{ url: 'https://example.com', lastModified: new Date() }];
}
```
Put `llms.txt`, `security.txt` (`public/.well-known/security.txt`), and icons in `public/`.

**JSON-LD**: render in a server component:
```tsx
<script type="application/ld+json" dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }} />
```
Escape `<` as `\u003c` when data includes user content.

**Images and fonts**: `next/image` (set `priority` on the LCP image only), `next/font` for self-hosted fonts with swap.

**Redirects and headers**: `redirects()` and `headers()` in `next.config.js` for 301 maps, HSTS, CSP, etc.

**Rendering**: prefer SSG/SSR/ISR for content pages. Avoid fetching primary content in `useEffect`.

## React SPA (Vite / CRA)
- Client-only rendering is the biggest risk: crawlers and AI bots may see an empty `<div id="root">`. Recommend SSR/prerendering (Next.js, Remix, Astro, or a prerender plugin) for any site that needs search or AI visibility.
- If staying SPA: `react-helmet-async` for per-route head tags, a build-time sitemap script, and static `public/robots.txt`.
- SPA fallback to `index.html` returns 200 for unknown URLs (soft 404s). Configure the host to return real 404s or use prerendered routes.

## WordPress
- Use an SEO plugin (Yoast, Rank Math, or SEOPress) for titles, metas, canonicals, sitemap, breadcrumbs, and base schema.
- Check Settings > Reading: "Discourage search engines" must be OFF at launch.
- Performance: caching plugin + CDN, image optimization (WebP/AVIF), remove unused plugins.
- Add `llms.txt` and `security.txt` to the site root via file manager or plugin.

## Static HTML / other
- Hand-write head tags per page; keep a template/partial so titles, canonicals, and OG tags aren't forgotten.
- Generate the sitemap with a script or a build tool.
- Redirects: `_redirects` (Netlify/Cloudflare Pages), `vercel.json` (Vercel), `.htaccess` (Apache), server block (nginx).
