---
title: Sitemap missing (Gatsby)
description: Add gatsby-plugin-sitemap so your Gatsby site's sitemap stays in sync with its pages.
sidebar:
  badge:
    text: Critical
    variant: danger
---

## What this means

There's no `static/sitemap.xml` and `gatsby-plugin-sitemap` isn't installed.

## How to fix it

Install the official plugin. It generates the sitemap from every page at build time, including pages created by `createPage` and the File System Route API:

```bash
npm install gatsby-plugin-sitemap
```

```js
// gatsby-config.js
module.exports = {
  siteMetadata: { siteUrl: 'https://example.com' }, // required by the plugin
  plugins: ['gatsby-plugin-sitemap'],
}
```

## Related fixes

- [gatsby-site-url-missing](/fixes/metadata/gatsby-site-url-missing)
- [gatsby-robots-missing](/fixes/crawlability/gatsby-robots-missing)
