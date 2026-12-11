---
title: Page missing Head export (Gatsby)
description: Give each Gatsby page its own title and description with the Head API.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

A page in `src/pages` has no `Head` export and doesn't render an SEO component (`<Seo>` or `<Helmet>`), so it has no title or description of its own. The 404 page is skipped.

## How to fix it

Use the Gatsby Head API (Gatsby 4.19+):

```jsx
export default function About() {
  return <h1>About us</h1>
}

export const Head = () => (
  <>
    <title>About us | Acme</title>
    <meta name="description" content="Who we are and what we build." />
  </>
)
```

If your starter ships a `Seo` component, render it from `Head`: `export const Head = () => <Seo title="About us" />`.

## Related fixes

- [gatsby-site-url-missing](/fixes/metadata/gatsby-site-url-missing)
