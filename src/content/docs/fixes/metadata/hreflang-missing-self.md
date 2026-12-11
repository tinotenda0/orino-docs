---
title: hreflang missing self-reference
description: Every page in an hreflang set must list its own URL.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

The page declares hreflang alternates but doesn't include an entry pointing at itself. Each page in a set must list every version, **including its own**. Without the self-reference, search engines may disregard the annotations on that page.

## How to fix it

Add an alternate for the page's own language and URL. On `https://example.com/de`:

```html
<link rel="alternate" hreflang="de" href="https://example.com/de" />   <!-- self -->
<link rel="alternate" hreflang="en" href="https://example.com/" />
<link rel="alternate" hreflang="fr" href="https://example.com/fr" />
```

The simplest way to stay correct is to render the **same** list of alternates on every page in the set.

## Related fixes

- [hreflang-no-return-link](/fixes/metadata/hreflang-no-return-link)
- [hreflang-missing-x-default](/fixes/metadata/hreflang-missing-x-default)
