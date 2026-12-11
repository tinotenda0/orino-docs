---
title: LocalBusiness schema incomplete
description: LocalBusiness structured data needs a name and a postal address.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

The page has `LocalBusiness` JSON-LD, or a subtype such as `Restaurant`, `Bakery` or `Dentist`, but it's missing a field Google requires for local business results: the business **`name`**, or an **`address`** given as a `PostalAddress` with at least a street address or locality.

## How to fix it

```json
{
  "@context": "https://schema.org",
  "@type": "Bakery",
  "name": "Crumbs",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "12 High Street",
    "addressLocality": "Leeds",
    "postalCode": "LS1 4AB",
    "addressCountry": "GB"
  }
}
```

Use the most specific subtype that fits your business. Schema.org lists them under [LocalBusiness](https://schema.org/LocalBusiness).

## Related fixes

- [schema-localbusiness-details](/fixes/structured-data/schema-localbusiness-details)
- [schema-organization-missing](/fixes/structured-data/schema-organization-missing)
