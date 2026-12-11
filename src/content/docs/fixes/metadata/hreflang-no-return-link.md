---
title: hreflang return link missing
description: "hreflang links must be reciprocal: if A points to B, B must point back to A."
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

One page lists another as a language alternate, but the other page doesn't list the first one back. Search engines require hreflang to be **reciprocal**. One-way annotations are ignored, so neither page gets the benefit.

Orino can only check pairs where both pages were fetched. Run with `--pages` to cover more of your site.

## How to fix it

Make sure every page in the set renders the same complete list of alternates. If `/` lists `/de`, then `/de` must list `/`:

```html
<!-- on https://example.com/de -->
<link rel="alternate" hreflang="de" href="https://example.com/de" />
<link rel="alternate" hreflang="en" href="https://example.com/" />
```

Generating the list from one shared config (a locales array, or Next.js `alternates.languages` in a shared layout) prevents pages from drifting out of sync.

## Related fixes

- [hreflang-missing-self](/fixes/metadata/hreflang-missing-self)
- [hreflang-invalid-code](/fixes/metadata/hreflang-invalid-code)
