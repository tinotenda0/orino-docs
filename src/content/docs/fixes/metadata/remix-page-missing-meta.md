---
title: Route missing meta export
description: Give each Remix / React Router page route its own title and description with a meta export.
sidebar:
  badge:
    text: Warning
    variant: caution
---

## What this means

A page route (one with a default export) has no `meta` export, so it has no title or description of its own. Search results fall back to whatever a parent route sets, or to nothing.

Resource routes, files without a default export such as `robots[.]txt.ts`, are skipped.

## How to fix it

```ts
import type { Route } from './+types/about' // React Router 7; Remix uses MetaFunction

export const meta: Route.MetaFunction = () => [
  { title: 'About us | Acme' },
  { name: 'description', content: 'Who we are and what we build.' },
  { property: 'og:title', content: 'About us | Acme' },
]
```

For dynamic routes, read the loader data inside `meta` to build a page-specific title.

## Related fixes

- [remix-root-missing-meta](/fixes/metadata/remix-root-missing-meta)
