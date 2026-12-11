---
title: LocalBusiness schema missing details
description: Add phone, opening hours, URL and location to your LocalBusiness structured data.
sidebar:
  badge:
    text: Info
    variant: note
---

## What this means

Your `LocalBusiness` schema has the required fields but is missing details Google recommends: `telephone`, `openingHoursSpecification`, `url` or `geo`. These feed the phone number, opening hours and map pin shown alongside local results.

This is reported as **Info** and doesn't affect your score.

## How to fix it

```json
{
  "telephone": "+44 113 496 0000",
  "url": "https://example.com",
  "geo": { "@type": "GeoCoordinates", "latitude": 53.7997, "longitude": -1.5492 },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "17:30"
    }
  ]
}
```

## Related fixes

- [schema-localbusiness-incomplete](/fixes/structured-data/schema-localbusiness-incomplete)
