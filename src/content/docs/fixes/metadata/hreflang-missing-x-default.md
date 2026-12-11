---
title: hreflang x-default missing
description: Add an x-default alternate for visitors whose language doesn't match any version.
sidebar:
  badge:
    text: Info
    variant: note
---

## What this means

The page has hreflang alternates but no `hreflang="x-default"`. `x-default` names the version to show when none of the listed languages matches the visitor, typically your main site or a language picker.

This is a recommendation, not a requirement, so it's reported as **Info** and doesn't affect your score.

## How to fix it

Add one more alternate to every page in the set:

```html
<link rel="alternate" hreflang="x-default" href="https://example.com/" />
```

## Related fixes

- [hreflang-missing-self](/fixes/metadata/hreflang-missing-self)
