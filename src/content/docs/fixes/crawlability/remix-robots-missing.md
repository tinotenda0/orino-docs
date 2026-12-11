---
title: robots.txt missing (Remix)
description: Add robots.txt to a Remix or React Router 7 app, as a static file or a resource route.
sidebar:
  badge:
    text: Critical
    variant: danger
---

## What this means

There's no `public/robots.txt` and no resource route serving `/robots.txt`. Search engines and AI crawlers have no crawl rules and no pointer to your sitemap.

## How to fix it

The simplest option is a static file at `public/robots.txt`. Running `npx orino-cli fix --url https://example.com` creates it for you:

```txt
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

To vary it per environment, for example to block crawlers on staging, use a resource route at `app/routes/robots[.]txt.ts` instead:

```ts
export const loader = () =>
  new Response(`User-agent: *\nAllow: /\n\nSitemap: ${process.env.SITE_URL}/sitemap.xml\n`, {
    headers: { 'Content-Type': 'text/plain' },
  })
```

## Related fixes

- [remix-sitemap-missing](/fixes/crawlability/remix-sitemap-missing)
