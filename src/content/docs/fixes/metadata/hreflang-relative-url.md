---
title: hreflang uses relative URLs
description: hreflang alternates must use absolute URLs, including the protocol.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

At least one `<link rel="alternate" hreflang>` on the page has a relative `href` such as `/fr`. Google requires fully-qualified URLs in hreflang annotations and may ignore relative ones.

## How to fix it

Write every alternate as an absolute URL:

```html
<!-- Before -->
<link rel="alternate" hreflang="fr" href="/fr" />
<!-- After -->
<link rel="alternate" hreflang="fr" href="https://example.com/fr" />
```

In Next.js, set `metadataBase` in the root layout so relative paths in `alternates.languages` are resolved to absolute URLs in the rendered HTML.

## Related fixes

- [hreflang-invalid-code](/fixes/metadata/hreflang-invalid-code)
- [hreflang-missing-self](/fixes/metadata/hreflang-missing-self)
