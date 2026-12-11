---
title: Sitemap missing (Remix)
description: Add a sitemap to a Remix or React Router 7 app with a sitemap[.]xml resource route.
sidebar:
  badge:
    text: Critical
    variant: danger
---

## What this means

There's no `public/sitemap.xml` and no resource route serving `/sitemap.xml`, so search engines have to discover your pages by following links.

## How to fix it

A resource route keeps the sitemap in sync with your data. Create `app/routes/sitemap[.]xml.ts`:

```ts
export async function loader() {
  const posts = await getPosts() // your data source
  const urls = ['/', '/about', ...posts.map(p => `/blog/${p.slug}`)]
  const xml = `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${urls.map(u => `  <url><loc>https://example.com${u}</loc></url>`).join('\n')}
</urlset>`
  return new Response(xml, { headers: { 'Content-Type': 'application/xml' } })
}
```

For a quick start, `npx orino-cli fix --url https://example.com` writes a static `public/sitemap.xml` listing your static routes. Dynamic routes like `blog.$slug` need adding by hand.

## Related fixes

- [remix-robots-missing](/fixes/crawlability/remix-robots-missing)
