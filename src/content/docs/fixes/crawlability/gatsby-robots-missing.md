---
title: robots.txt missing (Gatsby)
description: Add robots.txt to a Gatsby site with a static file or gatsby-plugin-robots-txt.
sidebar:
  badge:
    text: Critical
    variant: danger
---

## What this means

There's no `static/robots.txt` and `gatsby-plugin-robots-txt` isn't installed, so the built site has no robots.txt.

## How to fix it

Either add `static/robots.txt`, which Gatsby copies to the site root (`npx orino-cli fix` creates it), or install the plugin:

```bash
npm install gatsby-plugin-robots-txt
```

```js
// gatsby-config.js
module.exports = {
  siteMetadata: { siteUrl: 'https://example.com' },
  plugins: ['gatsby-plugin-robots-txt'],
}
```

## Related fixes

- [gatsby-sitemap-missing](/fixes/crawlability/gatsby-sitemap-missing)
- [gatsby-site-url-missing](/fixes/metadata/gatsby-site-url-missing)
