---
title: Product schema incomplete
description: Product structured data is missing fields Google requires for product rich results.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

The page has `Product` JSON-LD, but it's missing fields Google requires before it will show a product rich result:

- **`name`**
- **One of** `offers`, `review` or `aggregateRating`
- When `offers` is used: **`price`** (or `lowPrice` on an `AggregateOffer`) and **`priceCurrency`**

`image` isn't required, but Google recommends it and uses it in merchant listings.

## How to fix it

Fill in the missing fields. A complete minimal example:

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Ceramic Mug",
  "image": "https://example.com/images/mug.jpg",
  "offers": {
    "@type": "Offer",
    "price": "12.00",
    "priceCurrency": "GBP",
    "availability": "https://schema.org/InStock"
  }
}
```

Validate the result with Google's [Rich Results Test](https://search.google.com/test/rich-results).

## Related fixes

- [schema-product-missing](/fixes/structured-data/schema-product-missing)
