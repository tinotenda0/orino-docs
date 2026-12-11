---
title: Root route missing <Meta />
description: Render <Meta /> in app/root.tsx so route meta exports reach the HTML.
sidebar:
  badge:
    text: Critical
    variant: danger
---

## What this means

`app/root.tsx` doesn't render the `<Meta />` component. Remix and React Router only output the tags from your routes' `meta` exports where `<Meta />` is placed. Without it, **no page has a title, description or Open Graph tags**, however carefully each route defines them.

## How to fix it

Render `<Meta />` and `<Links />` inside `<head>`:

```tsx
import { Links, Meta, Outlet, Scripts, ScrollRestoration } from 'react-router' // or '@remix-run/react'

export default function App() {
  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        <Outlet />
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  )
}
```

## Related fixes

- [remix-page-missing-meta](/fixes/metadata/remix-page-missing-meta)
