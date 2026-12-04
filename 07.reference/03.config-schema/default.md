---
title: "Configuration Schema"
published: true
visible: true
taxonomy:
  audience: [webmaster, developer]
  difficulty: [intermediate]
  topic: [reference, configuration]
metadata:
  description: "Complete configuration schema reference for site.yaml and system.yaml"
---

# Configuration Schema

## site.yaml

```yaml
# REQUIRED
title: string                    # Site title

# OPTIONAL (with defaults)
description: ""                  # string — Site description
url: "http://localhost:8000"     # string — Canonical base URL

author:
  name: ""                       # string — Author name
  email: ""                      # string — Author email (optional)

metadata: {}                     # Record<string, string> — HTML meta tags

taxonomies:                      # string[] — Enabled taxonomy types
  - "category"
  - "tag"

routes: {}                       # Record<string, string> — Route aliases
redirects: {}                    # Record<string, string> — 301 redirects
home: null                       # string | null — Home page slug. Auto-detected if null.
cors_origins: []                 # string[] — Extra origins allowed for cross-origin API requests

feed:
  enabled: true                  # boolean — Generate /feed.xml and /atom.xml (default: true)
  items: 20                      # number  — Most-recent dated pages to include (default: 20)
  content: "summary"             # "summary" | "full" — Feed item body (default: "summary")

sitemap:
  exclude: []                    # string[] — Route prefixes to omit from /sitemap.xml
  changefreq: {}                 # Record<string, changefreq> — Per-route overrides (longest prefix wins)
  # Valid changefreq values: "always" | "hourly" | "daily" | "weekly" | "monthly" | "yearly" | "never"

http_cache:
  default_max_age: 0             # number — Browser max-age in seconds (0 = revalidate every time)
  default_swr: 60                # number — Default stale-while-revalidate in seconds
  rules:                         # Per-route overrides — longest matching prefix wins
    - pattern: "/blog"           # string — URL prefix or exact path
      max_age: 3600              # number — Browser max-age override
      stale_while_revalidate: 86400  # number — SWR override
    - pattern: "/search"
      no_store: true             # boolean — Emit Cache-Control: no-store (disables all caching)

# ── Public site user authentication ─────────────────────────────────────────
auth:
  mode: "dune"                   # "dune" | "external-jwt" (default: "dune")
  session_lifetime: 2592000       # number — Session TTL in seconds (default: 30 days)
  default_roles: any              # roles: value for pages that declare/inherit none (e.g. "any"); opt out per page with `roles: public`
  providers:
    github:
      client_id: "$GITHUB_CLIENT_ID"
      client_secret: "$GITHUB_CLIENT_SECRET"
    google:
      client_id: "$GOOGLE_CLIENT_ID"
      client_secret: "$GOOGLE_CLIENT_SECRET"
    discord:
      client_id: "$DISCORD_CLIENT_ID"
      client_secret: "$DISCORD_CLIENT_SECRET"
    magic_link:
      enabled: true              # boolean — Enable magic-link email login
    password:
      enabled: false             # boolean — Password login for local accounts (POST /auth/login); needs user_store other than "session"
  authz_store: "local"            # "local" — Permission tuple storage.
                               #   dune mode: defaults to "local".
                               #   external-jwt mode: no default — omit for JWT-claims-only authz,
                               #   set "local" to enable local polizy authz alongside the external IdP.
  # external-jwt mode options (used when mode: "external-jwt")
  jwt:
    secret: "$JWT_SECRET"        # string — HMAC-SHA256 shared secret (HS256)
    jwks_url: "https://..."       # string — JWKS endpoint for RS256 (Clerk, Auth0, etc.)
    user_id_claim: "sub"           # string — Claim containing user ID (default: "sub")
    email_claim: "email"          # string — Claim containing email (default: "email")
    roles_claim: "roles"          # string — Claim containing role(s) (default: "roles")

# ── Transactional email ───────────────────────────────────────────────────────
email:
  provider: "console"            # "smtp" | "resend" | "postmark" | "sendgrid" | "console"
  from: "hello@example.com"     # string — Default From address
  # SMTP
  smtp:
    host: "smtp.example.com"
    port: 587
    secure: false                # true = implicit TLS (port 465); false = STARTTLS
    user: "$SMTP_USER"
    pass: "$SMTP_PASS"
  # Resend
  resend:
    apiKey: "$RESEND_API_KEY"
  # Postmark
  postmark:
    apiKey: "$POSTMARK_API_KEY"
  # SendGrid
  sendgrid:
    apiKey: "$SENDGRID_API_KEY"

# ── Payments ──────────────────────────────────────────────────────────────────
payments:
  provider: "stripe"            # "stripe" — only provider in this release
  secret_key: "$STRIPE_SECRET_KEY"      # string — Stripe secret key
  webhook_secret: "$STRIPE_WEBHOOK_SECRET"  # string — Stripe webhook signing secret
  products:
    - id: "membership"          # string — Site-defined product ID (used in checkout URL)
      name: "Monthly Membership" # string — Human-readable name
      price_id: "price_xxx"     # string — Stripe Price ID
      role: "member"            # string — Role assigned to user on successful payment
      mode: "subscription"      # "subscription" | "payment" (default: "subscription")

# ── CDN cache invalidation ───────────────────────────────────────────────────
# See Deployment → CDN Cache Invalidation. IDs and keys accept "$ENV_VAR".
cdn:
  provider: "cloudflare"         # "cloudflare" | "fastly" | "bunny" | "custom"
  base_url: "https://example.com"  # string — required; public URL used to build purge URLs
  purge: "all"                   # "all" | "changed" — purge every address after a rebuild (default), or only what shows an edited text
  # Only the block named after the provider is read.
  cloudflare:
    zoneId: "$CF_ZONE_ID"
    apiToken: "$CF_API_TOKEN"
  fastly:
    serviceId: "$FASTLY_SERVICE_ID"
    apiKey: "$FASTLY_API_KEY"
  bunny:
    apiKey: "$BUNNY_API_KEY"
    pullZoneId: "$BUNNY_PULL_ZONE_ID"  # optional
  custom:
    purge_url: "https://cdn.example.com/purge"  # POST { urls: string[] }; not expanded
    api_token: "$CDN_PURGE_TOKEN"               # optional, sent as a Bearer token
```

```yaml
# Public forms (the forms themselves live in forms/*.yaml). No admin plugin needed.
forms:
  honeypot: "_hp"                # string — spam-trap field name; a form's own `honeypot` wins (default: "_hp")
  notifications:
    email:                       # sent through the `email:` provider above
      to: "hello@example.com"    # string | string[] — required
      subject: "New {form} submission"   # string — {form} = form name (optional)
      from: "forms@example.com"  # string — defaults to email.from (optional)
    webhook:
      url: "https://hooks.example.com/forms"
      secret: "$FORM_WEBHOOK_SECRET"     # string — HMAC-SHA256 signing secret ("$ENV_VAR" supported)
      allow_private: false       # boolean — allow private/loopback targets (default: false)
```

## system.yaml

```yaml
content:
  dir: "content"                 # string — Content directory path
  incremental_index: true        # boolean — A rebuild reads only the files that changed since the last one (default: true; see System Configuration → Content index rebuilds)
  extra_media_types: []          # string[] — more extensions served next to content, as downloads
                                 #   (see Media & Images → Adding file types)
  allow_tsx_format: ["admin"]    # string[] — roles that may create or edit .tsx pages
  allow_mdx_format: ["admin"]    # string[] — roles that may create or edit .mdx pages
  allow_trusted_html: ["admin"]  # string[] — roles that may create or edit pages with trusted_html
  max_upload_mb: 25              # number — largest file an editor can add to a page from the site (default: 25)

images:
  default_quality: 80            # number — 1-100
  cache_dir: ".dune/cache/images"  # string
  allowed_sizes:                 # number[] — widths/heights allowed for on-the-fly processing
    - 320
    - 640
    - 768
    - 1024
    - 1280
    - 1536
    - 1920

languages:
  supported: ["en"]              # string[] — Language codes
  default: "en"                  # string — Must be in supported list
  include_default_in_url: false  # boolean — /en/page vs /page

typography:
  orphan_protection: true        # boolean — Insert &nbsp; before last word in paragraphs

search:
  fail_on_startup: false         # boolean — Stop startup if a search engine fails to build (default: false = log, retry, fall back)
  refresh_delay_ms: 1000         # number — Wait this long after a content change before the search index refreshes; each change restarts the wait (default: 1000; 0 = refresh at once)
  analytics: false               # boolean — Count GET /api/search queries in runtime_dir/search-analytics.json (default: false; see Search → Query analytics)
  custom_fields: []               # string[] — Extra frontmatter field names to include in search index
                                 #   e.g. ["summary", "author", "series"]
  highlight: true               # boolean — Return highlighted excerpts with <mark> tags (default: true)
  excerpt_length: 160           # number — Character length of returned excerpts (default: 160)
  facets: []                    # Facet definitions for filtering search results
    # - field: "taxonomy.category"   # dot-path into frontmatter
    # - field: "template"
  fields:                       # Per-field relevance weight multipliers (default weight: 1)
    title:
      weight: 3                 # number — Boost title matches (default: 3)
    summary:
      weight: 2                 # number — Boost summary/description matches
    body:
      weight: 1                 # number — Body text weight (default: 1)

page_cache:
  enabled: false                 # boolean — Enable in-process rendered HTML cache (default: false)
  max_entries: 500               # number — Max pages held in memory; oldest evicted when full (default: 500)
  ttl: 30                        # number — Seconds before an entry is re-rendered (default: 30)
  warm: false                    # boolean — Pre-resolve all pages at startup (default: false)

logging:
  format: "text"                 # "text" | "json" — Log output format (default: "text")
                                 # "json" emits NDJSON lines for log aggregators (Loki, Datadog, etc.)
                                 # Override with DUNE_LOG_FORMAT env var
  level: "info"                  # "debug" | "info" | "warn" | "error" — Minimum level (default: "info")
                                 # Override with DUNE_LOG_LEVEL env var

tracing:
  enabled: false                 # boolean — Enable distributed tracing (default: false)
  endpoint: "http://localhost:4318/v1/traces"  # string — OTLP/HTTP collector URL
  service_name: "dune"           # string — Service name in all spans (default: "dune")
  sample_rate: 1.0               # number — 0.0–1.0 fraction of requests sampled (default: 1.0)

debug: false                     # boolean

# Feature flags (resolved once at startup; read with flag())
flags:
  comments: true                # boolean — static value
  new_editor: false
  beta_search: "env:ENABLE_BETA_SEARCH"  # string — resolves from env var at startup

data_dir: "data"                 # string — Persistent data directory (form submissions, admin users). Git-tracked. Replaces the removed admin.data_dir.
runtime_dir: ".dune/admin"       # string — Machine-local runtime state (job state, revision history, staging, scheduled actions, search analytics, sessions). Not git-tracked. Replaces the removed admin.runtime_dir. The default still carries the admin's name so existing sites keep their state.
role_grants:                     # mapping — which groups hold the admin-tier relations on the site: group -> admin | editor | author. Default: admin, editor and author each hold their own. Remap (staff: editor), keep a subset, or {} to switch the group-level grants off.
  admin: admin
  editor: editor
  author: author
max_revisions: 50                # number — Revisions kept per page; the oldest is pruned on each save, 0 keeps all (default: 50). Replaces the removed admin.max_revisions.

# Incoming webhooks — let external systems trigger actions via POST /api/webhook/incoming
webhooks:
  incoming:
    - token: "$DEPLOY_WEBHOOK_TOKEN"   # string — pre-shared token ("$ENV_VAR" expansion supported)
      actions: [rebuild]               # Array<"rebuild" | "purge-cache">
    - token: "$CACHE_WEBHOOK_TOKEN"
      actions: [purge-cache]
```

Valid incoming webhook `actions`: `rebuild` (re-indexes content), `purge-cache` (clears the processed image cache). See [Webhooks](../webhooks).

## Admin plugin config

The admin is a plugin; its settings are the `config:` of its entry in `plugins:` (`config/site.yaml`), not a core section. Core has no `admin:` key and refuses one in `system.yaml`.

```yaml
plugins:
  - src: jsr:@dune/plugin-admin@^5
    config:
      path: "/admin"                 # string — URL prefix for the admin panel (default: "/admin")
      session_lifetime: 86400         # number — Session lifetime in seconds (default: 86400 = 24 h)
      max_upload_mb: 100              # number — Upload limit in MB (default: 100)
      git_commit: false              # boolean — Auto-commit to git after every page save/publish (default: false)
      auth_provider:
        type: local                  # the only supported value; omit for the same result
      audit:
        enabled: true                # boolean — Audit log (default: true)
        log_file: "audit.log"        # string — must resolve under the site root
      machine_translation:           # optional; see Machine translation
        provider: deepl              # "deepl" | "google" | "libretranslate"
        api_key: "$DEEPL_API_KEY"
        base_url: "https://..."      # libretranslate only
      # Outbound webhooks — fired on content mutation events
      webhooks:
        - url: "https://hooks.example.com/content"
          secret: "$WEBHOOK_SECRET"   # string — HMAC-SHA256 signing secret ("$ENV_VAR" expansion supported)
          label: "My integration"     # string — Human-readable label for delivery logs (optional)
          enabled: true               # boolean — Disable without removing (default: true)
          events:                     # WebhookContentEvent[] — which events trigger this endpoint
            - onPageCreate
            - onPageUpdate
            - onPageDelete
            - onPageMove
            - onWorkflowChange
```

Valid `events` values: `onPageCreate`, `onPageUpdate`, `onPageDelete`, `onPageMove`, `onWorkflowChange`. See [Webhooks](../webhooks) for full documentation.

`data_dir` (system.yaml) contains user accounts, form submissions, and editorial comments — it should be committed to version control. `runtime_dir` (system.yaml) contains ephemeral session, revision, staging, and analytics data — keep it in `.gitignore`.

## theme config

Set in `config/site.yaml` (or `dune.config.ts`):

```yaml
# Registered theme packages (JSR/npm or local path)
themes:
  - name: paper                    # string — Logical name (URLs, inheritance, activation)
    src: jsr:@dune/theme-paper@1.0.0  # string — Pinned jsr:/npm: specifier or ./path

theme:
  name: "default"                # string — Active theme name
  src: null                      # string | null — When set, active theme loads from this package
  parent: null                   # string | null — Parent for inheritance (overrides theme.yaml on active theme)
  custom: {}                     # Record<string, unknown> — Theme-specific settings (admin Themes page)
```

`themes:` is the install registry — it records which packages are available on the site. `theme.name` selects which theme is active. A local folder at `themes/{name}/` and a registered package can share the same logical name: use `theme.src` when the active theme should come from the package, or leave `src` unset to use the local folder (with optional `parent:` pointing at a package).

Package specifiers must name a version — exact, or a `^`/`~` range — so `minimumDependencyAge` can still fall back to an older, aged-in match when needed. Import-map aliases in `deno.json` are resolved when loading.

Changing `minimumDependencyAge`'s `exclude` list doesn't take effect until the lockfile is refreshed — `deno.lock` pins whatever version was already resolved, and neither `--reload` nor a fresh module cache overrides an existing lockfile entry. Run `dune lockfile:sync` (or delete `deno.lock` and let it regenerate) after editing `exclude`, or the old, already-locked version keeps loading regardless of the new config.

## plugins config

```yaml
plugins:
  plugin-name:                   # Plugin-specific config (arbitrary keys)
    key: value
```

## Validation

Run `dune config:validate` to check your config files. The validator produces actionable error messages:

```
✗ Config error in config/site.yaml:
  → site.taxonomies must be an array of strings
  → Got: "category, tag" (string)
  → Did you mean: ["category", "tag"]?
```
