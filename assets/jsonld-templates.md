# JSON-LD Templates

Replace every placeholder with real data. Only mark up content that is visible on the page. Use `@id` to link entities.

## Organization + WebSite (site-wide, in the root layout)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Brand Name",
      "url": "https://example.com",
      "logo": "https://example.com/logo.png",
      "sameAs": ["https://www.linkedin.com/company/brand", "https://x.com/brand"],
      "contactPoint": { "@type": "ContactPoint", "contactType": "customer support", "email": "hello@example.com" }
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com",
      "name": "Brand Name",
      "publisher": { "@id": "https://example.com/#organization" }
    }
  ]
}
```

## LocalBusiness
```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://example.com/#localbusiness",
  "name": "Brand Name",
  "image": "https://example.com/storefront.jpg",
  "telephone": "+00-000-0000000",
  "address": { "@type": "PostalAddress", "streetAddress": "Street", "addressLocality": "City", "addressRegion": "Region", "postalCode": "00000", "addressCountry": "XX" },
  "geo": { "@type": "GeoCoordinates", "latitude": 0.0, "longitude": 0.0 },
  "openingHours": "Mo-Fr 09:00-18:00",
  "url": "https://example.com"
}
```

## BreadcrumbList
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Blog", "item": "https://example.com/blog" },
    { "@type": "ListItem", "position": 3, "name": "Post Title" }
  ]
}
```

## Article / BlogPosting
```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "Post Title",
  "image": ["https://example.com/post-cover.jpg"],
  "datePublished": "2026-01-01T09:00:00+00:00",
  "dateModified": "2026-01-15T09:00:00+00:00",
  "author": { "@type": "Person", "name": "Author Name", "url": "https://example.com/authors/name" },
  "publisher": { "@id": "https://example.com/#organization" },
  "mainEntityOfPage": "https://example.com/blog/post-slug"
}
```

## FAQPage (only for FAQs visible on the page)
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Question text exactly as shown on the page?",
      "acceptedAnswer": { "@type": "Answer", "text": "Answer text exactly as shown on the page." }
    }
  ]
}
```

## Product
```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product Name",
  "image": ["https://example.com/product.jpg"],
  "description": "Short description",
  "sku": "SKU123",
  "brand": { "@type": "Brand", "name": "Brand Name" },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/product",
    "priceCurrency": "USD",
    "price": "0.00",
    "availability": "https://schema.org/InStock"
  }
}
```
Add `aggregateRating` / `review` only if real, visible reviews exist on the page.

## Service
```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Service Name",
  "provider": { "@id": "https://example.com/#organization" },
  "areaServed": "Region or Country",
  "description": "What the service includes"
}
```
