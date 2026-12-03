---
title: "CDN Cache Invalidation"
published: true
visible: true
taxonomy:
  audience: [webmaster, developer]
  difficulty: [intermediate]
  topic: [deployment, cdn, caching]
metadata:
  description: "Automatically purge CDN edge caches when Dune rebuilds your content"
---

# CDN Cache Invalidation

After Dune rebuilds its content index, it can send purge requests to your CDN so that edge-cached pages are fetched again. By default every rebuild purges the address of every public page, including addresses that stopped serving (a deleted, moved or unpublished page); [`purge: changed`](#purging-only-what-changed) cuts that down on a large site.

## Configuration

Add a `cdn:` block to `config/site.yaml`:

```yaml
cdn:
  provider: cloudflare
  base_url: "https://example.com"   # required: the public URL of the site on the CDN
  cloudflare:
    zoneId: "$CF_ZONE_ID"
    apiToken: "$CF_API_TOKEN"
```

- `provider` and `base_url` are both required. Without `base_url` nothing is purged, and Dune logs `cdn.purge.disabled` at startup.
- Each provider reads its settings from a block named after it. The keys inside are case-sensitive.
- `cdn:` in `config/system.yaml` is ignored.

Provider IDs, keys and tokens can be `"$ENV_VAR"` references, read from the process environment at startup, so that secrets stay out of committed config files. The whole value must be the reference (`${VAR}` is not recognised). `base_url` and `purge_url` are not expanded. An unset or empty variable counts as a missing value: if the value is required, Dune logs `cdn.provider.misconfigured` and sends no purges.

## Purging only what changed

Every rebuild purges every public address (`purge: all`, the default). On a large site that is many provider calls per save. Set `purge: changed` to purge only what shows an edited text:

```yaml
cdn:
  provider: cloudflare
  base_url: "https://example.com"
  purge: changed
```

When a rebuild only changed the text of existing pages, Dune purges those pages, the pages above them in the folder tree (which include their modules and list their children) and the home page. A rebuild that changed nothing purges nothing. Any other change still purges everything: a page added, removed, moved, published or unpublished, or any frontmatter change, because those can alter navigation, lists and taxonomy pages anywhere.

The catch: a page elsewhere that lists or embeds that text, such as a "latest posts" block in a layout or a collection on an unrelated page, is not purged and stays cached until its own cache lifetime ends. Use `changed` when that is acceptable, or when those blocks have short cache lifetimes.

## Providers

### Cloudflare

```yaml
cdn:
  provider: cloudflare
  base_url: "https://example.com"
  cloudflare:
    zoneId: "$CF_ZONE_ID"       # required: shown on the zone's overview page in the Cloudflare dashboard
    apiToken: "$CF_API_TOKEN"   # required: API token with Cache Purge permission
```

Calls the [Cloudflare Cache Purge API](https://developers.cloudflare.com/api/operations/zone-purge) (`POST /zones/{zoneId}/purge_cache`) with up to 30 URLs per request.

### Fastly

```yaml
cdn:
  provider: fastly
  base_url: "https://example.com"
  fastly:
    serviceId: "$FASTLY_SERVICE_ID"   # required
    apiKey: "$FASTLY_API_KEY"         # required
```

Sends a `PURGE` request to each page URL, with the key in the `Fastly-Key` header. `serviceId` must be set, although per-URL purging does not send it.

### BunnyCDN

```yaml
cdn:
  provider: bunny
  base_url: "https://example.com"
  bunny:
    apiKey: "$BUNNY_API_KEY"               # required
    pullZoneId: "$BUNNY_PULL_ZONE_ID"      # optional, not used by per-URL purging
```

Calls `POST https://api.bunny.net/purge?url=...` for each page URL.

### Custom endpoint

```yaml
cdn:
  provider: custom
  base_url: "https://example.com"
  custom:
    purge_url: "https://cdn.example.com/purge"   # required
    api_token: "$CDN_PURGE_TOKEN"                # optional
```

Dune sends `POST {purge_url}` with the body `{ "urls": ["https://example.com/blog/post-1", ...] }`. When `api_token` has a value it is sent as `Authorization: Bearer {api_token}`; if its variable is unset, the request goes out without that header. The endpoint should answer 2xx. Redirects are not followed, and URLs that resolve to private or loopback addresses are refused.

## When purges happen

A purge follows every successful content rebuild in a running server, for example one triggered by the [incoming webhook](../../webhooks), a scheduled publish or unpublish date, or a plugin that rebuilds after writing content.

Starting the server does not purge, and neither does `dune cache:rebuild`.

## What gets purged

Dune purges the address of every published, routable page, not only of the pages that changed. Each URL is `base_url` followed by the path:

| Page | Purged paths |
|------|--------------|
| Any page | its route, for example `/about/` |
| Home page | its route and `/` |

On a site with more than one language, with `en` as the default and `de` as a second language:

| Page | Purged paths |
|------|--------------|
| English (default) | `/about/`, and `/de/about/`, which shows the English page while there is no German one |
| German | `/de/about/` |
| Home page | also `/`, `/de` and `/de/` |
| With `include_default_in_url: true` | also the `/en/...` form of each English path |

A multilingual site therefore sends up to (pages × languages) URLs per rebuild, plus the home page addresses.

Pages that were deleted, moved or unpublished since the previous rebuild are purged once more at their old address. If a purge fails, those addresses are sent again after the next rebuild. Dune keeps them in memory, so pages removed while the server is stopped are not purged.

URLs are sent in batches of up to 30; if a batch fails, the remaining batches of that rebuild are not sent.

Not covered, so rely on your CDN's TTL or purge these separately:

- aliases defined under `routes:` in `config/site.yaml`
- `/en/...` addresses when `include_default_in_url` is `false`
- URLs with query strings
- media, theme assets, feeds and the sitemap

## Logs

| Message | Level | Meaning |
|---------|-------|---------|
| `cdn.provider.misconfigured` | warn | A required provider setting is missing; no purges are sent |
| `cdn.provider.unknown` | warn | `provider` is not one of the four above |
| `cdn.purge.disabled` | warn | `base_url` is missing; no purges are sent |
| `cdn.purge.failed` | warn | A purge request failed; `reason` carries the provider's response. The rebuild itself still succeeds |
| `cdn.purge.completed` | debug | Purge finished (logged only with `debug: true` and log level `debug` in `system.yaml`) |

## Verifying purges

With the server running, trigger a rebuild through the [incoming webhook](../../webhooks) and watch the server log:

```bash
curl -X POST https://your-site.com/api/webhook/incoming \
  -H "Authorization: Bearer $DEPLOY_WEBHOOK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"actions":["rebuild"]}'
```
