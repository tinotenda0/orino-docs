---
title: siteMetadata.siteUrl missing
description: Set siteMetadata.siteUrl in gatsby-config so sitemaps and absolute URLs work.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

`gatsby-config` has no `siteMetadata.siteUrl`. `gatsby-plugin-sitemap` and `gatsby-plugin-robots-txt` need it to build absolute URLs, and SEO components use it for canonical and Open Graph URLs. Without it, those come out relative or broken.

## How to fix it

```js
// gatsby-config.js
module.exports = {
  siteMetadata: {
    title: 'Acme',
    siteUrl: 'https://example.com', // no trailing slash
  },
}
```

## Related fixes

- [gatsby-sitemap-missing](/fixes/crawlability/gatsby-sitemap-missing)
- [gatsby-page-missing-head](/fixes/metadata/gatsby-page-missing-head)
