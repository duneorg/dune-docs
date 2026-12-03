---
title: "System Configuration"
published: true
visible: true
taxonomy:
  audience: [webmaster, developer]
  difficulty: [intermediate]
  topic: [configuration]
metadata:
  description: "Engine behavior configuration: cache, content, images, languages"
---

# System Configuration

`config/system.yaml` controls how the Dune engine behaves — page caching, content parsing, image handling, and more.

## Full reference

```yaml
# Content settings
content:
  dir: "content"                  # content directory (relative to site root)
  incremental_index: true         # a rebuild reads only the files that changed
  allow_tsx_format: ["admin"]     # roles that may edit .tsx pages (server code)
  allow_mdx_format: ["admin"]     # roles that may edit .mdx pages (server code)
  allow_trusted_html: ["admin"]   # roles that may edit pages served unsanitized

# Rendered-page cache (server mode)
page_cache:
  enabled: false
  ttl: 30                         # seconds

# Image processing
images:
  default_quality: 80             # JPEG/WebP quality (1-100)
  cache_dir: ".dune/cache/images"
  allowed_sizes: [320, 640, 768, 1024, 1280, 1536, 1920]   # prevent resize attacks

# Language support
languages:
  supported: ["en"]
  default: "en"
  include_default_in_url: false   # if true: /en/page, if false: /page

# Typography
typography:
  orphan_protection: true         # prevent single-word last lines in paragraphs

# Where form submissions (and admin users) are stored; git-track it
data_dir: data

# Incoming webhooks: let an external system trigger rebuild / purge-cache
# webhooks:
#   incoming:
#     - token: "$DEPLOY_WEBHOOK_TOKEN"
#       actions: [rebuild]

# Session persistence
session_store:
  type: "local"                   # "local", "kv", or "redis"
  # url: "$REDIS_URL"             # required when type is "redis"

# Debug mode
debug: false

# Feature flags, read anywhere with flag() (see Feature Flags)
flags:
  comments: true
  beta_search: "env:ENABLE_BETA_SEARCH"
```

## Content index rebuilds

### `content.incremental_index`

Default: `true`

Dune keeps an index of your pages (routes, titles, taxonomy, gating) and rebuilds it after a save in the editor or admin, an incoming webhook, or a watched change under `dune dev`. A rebuild lists the content folder and reads again only the files whose modification time changed since the last one, and keeps the index entry of every other file. On a site of 4500 pages that took a rebuild from about 490 ms to about 280 ms.

Dune reads every file again, whatever the setting, when:

- it starts, or `dune cache:rebuild` runs (a separate process, which always starts from nothing);
- the theme's templates, the supported languages, the search facet fields or the blueprints changed since the last rebuild, because those decide a file's route, language and validation, including for files nobody edited;
- a file was modified within two seconds of the previous rebuild, because two saves within the clock's resolution can have the same modification time;
- the storage reports no modification time for it (the in-memory storage, some file systems): such a file is always read again.

Files with a `publish_date` or `unpublish_date` are always read again, so a page goes live and offline on time.

Turn it off to read every file on every rebuild, for instance if the content folder is on a file system whose modification times you don't trust:

```yaml
content:
  incremental_index: false
```

## Session store

`session_store` controls where admin and public-auth sessions are persisted. Defaults to `local` (file-backed, single-process) when omitted.

| Backend | Storage | Best for |
|---------|---------|----------|
| `local` | File-backed, via the site's storage adapter | Single-process deployments, local development |
| `kv` | Deno KV | Deno Deploy or any multi-isolate environment (auto-selected there even if unset) |
| `redis` | Redis, via `ioredis` | Traditional multi-process deployments behind a load balancer |

`url` is required when `type` is `redis`, and supports `$ENV_VAR` expansion:

```yaml
session_store:
  type: "redis"
  url: "$REDIS_URL"
```

Admin sessions and public-auth sessions (see [Public Auth](/docs/authentication/public-auth)) share this same backend selection but are kept in separate namespaces — a directory prefix for `local`/`kv`, a key prefix for `redis` — so the two never collide.

## Environment-specific overrides

Development and production often need different settings. Put overrides in `config/env/{name}/`:

`config/env/development/system.yaml`:
```yaml
debug: true
page_cache:
  enabled: false
```

`config/env/production/system.yaml`:
```yaml
debug: false
page_cache:
  enabled: true
  ttl: 60
```

### Environment detection

Dune detects the current environment in this order:

1. `DUNE_ENV` environment variable (explicit)
2. `DENO_DEPLOYMENT_ID` exists → `"production"` (Deno Deploy auto-detection)
3. Default: `"development"`

Set `DUNE_ENV` in your deploy script:

```bash
DUNE_ENV=production dune serve
```

## Typography

### `orphan_protection`

Default: `true`

When enabled, Dune inserts a non-breaking space (`&nbsp;`) before the last word of every rendered paragraph. This prevents typographic orphans — single words stranded alone on the last line.

Disable if you're post-processing HTML output yourself or if your theme handles orphan prevention:

```yaml
typography:
  orphan_protection: false
```
