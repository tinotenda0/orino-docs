---
title: Invalid hreflang code
description: Use ISO language and region codes in hreflang so search engines don't ignore your alternates.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

One or more `hreflang` values on the page aren't valid language codes. Search engines silently ignore alternates they can't parse, so those language versions won't be shown to the right users.

The format is a language code ([ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)), optionally followed by a hyphen and a region code ([ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)), or the special value `x-default`. The most common mistakes:

| Wrong | Right | Why |
|-------|-------|-----|
| `en-UK` | `en-GB` | The UK's ISO region code is GB |
| `en_US` | `en-US` | Hyphen, not underscore |
| `english` | `en` | Two- or three-letter codes only |

## How to fix it

```html
<link rel="alternate" hreflang="en-GB" href="https://example.com/" />
<link rel="alternate" hreflang="fr" href="https://example.com/fr" />
<link rel="alternate" hreflang="x-default" href="https://example.com/" />
```

In Next.js (App Router), set them through the Metadata API:

```ts
export const metadata = {
  alternates: {
    canonical: 'https://example.com/',
    languages: { 'en-GB': 'https://example.com/', fr: 'https://example.com/fr' },
  },
}
```

## Related fixes

- [hreflang-missing-self](/fixes/metadata/hreflang-missing-self)
- [hreflang-no-return-link](/fixes/metadata/hreflang-no-return-link)
