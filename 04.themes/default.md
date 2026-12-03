---
title: "Themes"
published: true
visible: true
taxonomy:
  audience: [webmaster, developer]
  difficulty: [intermediate]
  topic: [themes]
metadata:
  description: "Using and creating Dune themes"
collection:
  items:
    "@self.children": true
  order:
    by: order
    dir: asc
---

# Themes

Themes control how your content looks. They're collections of JSX/TSX templates, components, and static assets.

## Theme structure

```
themes/
└── my-theme/
    ├── theme.yaml            # Theme manifest
    ├── templates/            # Page templates (one per content type)
    │   ├── default.tsx       # default.md → this template
    │   ├── post.tsx          # post.md → this template
    │   ├── blog.tsx          # blog.md → this template
    │   └── error.tsx         # 404 and error pages
    ├── components/           # Shared components
    │   ├── layout.tsx        # Base layout wrapper
    │   ├── header.tsx
    │   ├── footer.tsx
    │   └── nav.tsx
    ├── islands/              # Interactive client components (Fresh islands)
    │   ├── search.tsx
    │   └── mobile-nav.tsx
    └── static/               # Theme assets
        ├── styles.css
        └── fonts/
```

## The theme manifest

`theme.yaml`:
```yaml
name: my-theme
version: 1.0.0
description: "A clean documentation theme"
author: "Your Name"
parent: default             # optional: inherit from another theme
```

## Using a theme

Set the active theme in `config/site.yaml` under the `theme` key:

```yaml
theme:
  name: my-theme
```

> **Common mistake**: `theme:` belongs in `config/site.yaml`, not `config/system.yaml`. Putting it in `system.yaml` silently has no effect — the theme won't load.

## Package themes (JSR/npm)

Themes can be installed as version-pinned packages instead of copying files into `themes/`. Register packages under `themes:` and activate by name:

```yaml
themes:
  - name: paper
    src: jsr:@dune/theme-paper@1.0.0

theme:
  name: paper
  src: jsr:@dune/theme-paper@1.0.0   # when the active theme *is* the package
```

Install from the CLI:

```bash
dune theme:install jsr:@dune/theme-paper@1.0.0 --activate
```

This writes the `themes:` entry, adds the import to `deno.json`, and syncs `deno.lock`. Package themes are resolved from the module graph — they are not extracted into `themes/`.

### Themes loaded from files

A theme copied into `themes/` (a release ZIP, for example) or used from a local path resolves its imports through your site's `deno.json`. Themes take their types and helpers from `@dune/theme-api`, so that file needs:

```json
"imports": {
  "@dune/theme-api": "jsr:@dune/theme-api@^1"
}
```

`dune new` writes the entry, and `dune upgrade` and `dune theme:install ./path` add it when it is missing. Without it the theme's templates that use the package fail to load, and Dune logs a warning that says which line to add the first time one does. Package themes installed from JSR don't need it.

**Local overrides** stay in `themes/my-brand/` with `parent:` pointing at a registered package name or pinned specifier. See [Theme Inheritance](themes/inheritance).

Optionally pass theme-specific settings under `custom:`:

```yaml
theme:
  name: my-theme
  custom:
    primaryColor: "#1a1a2e"
    showSidebar: true
```

Or set it programmatically in `dune.config.ts`:

```typescript
export default {
  theme: {
    name: "my-theme",
    custom: {
      primaryColor: "#1a1a2e",
      showSidebar: true,
    },
  },
};
```
