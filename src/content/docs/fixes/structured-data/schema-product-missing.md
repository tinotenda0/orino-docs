---
title: Product schema missing
description: Add Product structured data to product pages so Google can show price, availability and ratings.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

The page is marked as a product page, via `og:type="product"` or a `product:price:amount` meta tag, but it has no `Product` JSON-LD. Without it Google can't show product rich results: price, stock status and star ratings under your listing.

Orino only treats a page as a product page when it carries one of those explicit signals. It never guesses from page text.

## How to fix it

Add a `Product` block to the page:

```html
<script type="application/ld+json">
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
</script>
```

Most e-commerce platforms (Shopify, WooCommerce) emit this for you. If yours doesn't, check that the theme hasn't removed it.

## Related fixes

- [schema-product-incomplete](/fixes/structured-data/schema-product-incomplete)
