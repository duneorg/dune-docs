---
title: "Search"
published: true
visible: true
taxonomy:
  audience: [developer]
  difficulty: [beginner]
  topic: [reference, api]
metadata:
  description: "Full-text search index, query syntax, autocomplete, faceted search, and analytics"
---

# Search

Dune includes a built-in full-text search engine that indexes all published, routable content at startup. It is available via the REST API and powers the admin panel's content search.

## How it works

Search uses an in-memory inverted index built from:

- Page **title** (boosted 3×)
- Page **taxonomy values** (boosted 2×)
- Page **body text** (stripped of Markdown/HTML syntax)
- Page **template** name
- Any **custom frontmatter fields** you add via `system.search.custom_fields`

The index is built at startup and refreshed after every content rebuild, in `dune serve` and `dune dev` alike (a page saved in the admin, an inline edit, a plugin calling `engine.rebuild()`). The refresh runs in the background and bursts of saves are coalesced, so search is current shortly *after* the rebuild finishes, not at the moment it returns. The taxonomy and collections are current as soon as it returns. It is not persisted to disk — a restart triggers a full rebuild.

## When the index refreshes

After a content change (a save in the editor or admin, an incoming webhook, a watched change), the search index refreshes in the background once changes pause for `search.refresh_delay_ms` (default 1000 ms). Each change restarts the wait, but a refresh is never put off for longer than five times the delay, so a long editing session still gets refreshes.

What that means for search:

- A saved change shows up in search results about one second after the last save, and up to about five seconds into continuous editing.
- A page you unpublish or delete stays searchable for that long. Hiding it from the page itself is immediate; only the search index lags.
- Set `refresh_delay_ms: 0` to refresh right after every change. A refresh re-reads every page, so on a large site that slows the saves that follow.

```yaml
# config/system.yaml
search:
  refresh_delay_ms: 1000
```

## Custom indexed fields

By default only the fields above are indexed. To make additional frontmatter fields searchable, list them in your system config:

```yaml
# config/system.yaml
search:
  custom_fields:
    - summary
    - author
    - series
```

Custom field values are extracted during index build alongside the page body — no extra file I/O. String values and arrays of strings are both supported.

## Configurable field weights

Override the default relevance multipliers per field:

```yaml
# config/system.yaml
search:
  fields:
    title:
      weight: 5      # default: 3
    summary:
      weight: 3      # custom field — give it extra weight
    body:
      weight: 1      # default: 1
```

Any field name listed in `fields.` receives the given multiplier. Fields not listed use a default weight of `1`. The built-in title and taxonomy boosts are replaced by the values here when the key is present.

## Facets

Define facet fields to enable filtering by exact frontmatter values:

```yaml
# config/system.yaml
search:
  facets:
    - field: "taxonomy.category"
    - field: "template"
    - field: "author"
```

Field paths use dot notation into the page's frontmatter structure. `taxonomy.category` extracts the `category` taxonomy values; `template` is the page template name.

### Facet filtering via the API

Pass `facet[{field}]={value}` query parameters to `/api/search`:

```
GET /api/search?q=deno&facet[taxonomy.category]=tutorial&facet[template]=post
```

Multiple values for the same facet are OR'd together:

```
GET /api/search?q=deno&facet[taxonomy.tag]=deno&facet[taxonomy.tag]=fresh
```

### Facet counts in response

When facets are configured, the API response includes a `facets` map with occurrence counts for each configured field across the result set:

```json
{
  "items": [...],
  "total": 12,
  "facets": {
    "taxonomy.category": { "tutorial": 8, "guide": 4 },
    "template": { "post": 10, "page": 2 }
  }
}
```

Use counts to build a facet sidebar that shows how many results each filter value would return.

## Highlights

By default, search results include a `highlights` array listing the query terms that matched (for use with `<mark>` tags). Highlights are enabled by default and can be turned off:

```yaml
search:
  highlight: false       # default: true
  excerpt_length: 200    # character length of the excerpt field (default: 160)
```

Result items include a `highlights` field when enabled:

```json
{
  "route": "/blog/hello-world",
  "title": "Hello World",
  "excerpt": "…the <mark>Deno</mark> runtime makes it easy to…",
  "highlights": ["deno"],
  "score": 8.5
}
```

The `excerpt` field already has match terms wrapped in `<mark>` tags when `highlight: true`.

## Query syntax

Queries are split into terms by whitespace. A term is a sequence of two or more non-punctuation characters. Single-character terms are ignored.

| Behaviour | Example |
|-----------|---------|
| Single term | `deno` — matches pages containing "deno" |
| Multi-term (AND boost) | `deno fresh` — matches pages containing both; all-terms matches are ranked higher |
| Prefix matching | `dep` — also matches "deno", "deploy", "dependencies" |
| Case insensitive | `Deno` and `deno` produce identical results |

There is no special syntax for phrases, boolean operators, or field-specific searches. All terms are matched against the combined text field.

## Relevance scoring

Each result is assigned a score. Higher scores rank first.

| Signal | Score contribution |
|--------|-------------------|
| Term appears in title | +3 per term |
| Exact title match | +5 |
| Term appears in taxonomy value | +2 per match |
| Term appears in body | +1 per occurrence (capped at 5 per term) |
| All terms match | ×1.5 multiplier applied to total |

## REST API

### Full-text search (with filters)

```
GET /api/search
```

Query parameters:

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `q` | string | `""` | Search query |
| `template` | string | — | Filter by template name |
| `published` | `"true"` \| `"false"` | — | Filter by publish status |
| `lang` | string | — | Filter by language code |
| `from` | string (`YYYY-MM-DD`) | — | Filter pages with `date ≥ from` |
| `to` | string (`YYYY-MM-DD`) | — | Filter pages with `date ≤ to` |
| `taxonomy[{name}][]` | string | — | Filter by taxonomy value — repeatable |
| `sort` | `"relevance"` \| `"date"` | `"relevance"` | Result ordering |
| `type` | string | — | Filter by a facet value on the `subtype` field (`"all"` or omitted = no filter) |
| `limit` | number | `system.search.page_size` or 20 (max 500) | Maximum results to return |
| `offset` | number | 0 | Number of results to skip — page through a result set alongside `limit` |

Taxonomy filters use bracket notation and can be repeated:
```
GET /api/search?q=deno&taxonomy[tag][]=deno&taxonomy[tag][]=fresh&taxonomy[category][]=tutorial
```

`sort=date` and `type` require a `subtype` facet field declared via `system.search.facets` in `site.yaml` — see [Facets](#facets):

```
GET /api/search?q=deno&sort=date&type=tutorial
```

Page through results with `limit`/`offset`:

```
GET /api/search?q=deno&limit=20&offset=20
```

Set a site-wide default page size instead of relying on the built-in fallback (20 for `/api/search`, 50 for the SSR `/search` page):

```yaml
# config/system.yaml
search:
  page_size: 30
```

Response:

```json
{
  "items": [
    {
      "route": "/blog/hello-world",
      "title": "Hello World",
      "template": "post",
      "date": "2025-06-15",
      "taxonomy": { "tag": ["deno", "fresh"] },
      "score": 8.5,
      "excerpt": "...the Deno runtime makes it easy to..."
    }
  ],
  "total": 3,
  "query": "deno",
  "filters": {
    "template": null,
    "taxonomy": { "tag": ["deno"] }
  },
  "facets": {
    "subtype": { "tutorial": 8, "guide": 4 }
  },
  "hasMore": true,
  "offset": 0
}
```

`facets` is populated whenever the active search engine implements `facetCounts()` (the built-in engine and `@dune/plugin-meilisearch` both do); it's an empty object otherwise. `hasMore` tells you whether another page exists at `offset + limit`, without a separate total-count query.

The `excerpt` field is a 120-character window around the first term match in the page body.

An empty query (`q=`) with no filters returns an empty `items` array — it does not return all pages.

### Autocomplete suggestions

```
GET /api/search/suggest?q={prefix}
```

Returns up to 10 completion suggestions for the given prefix. Scans the inverted index terms and page titles for prefix matches.

| Param | Type | Description |
|-------|------|-------------|
| `q` | string | Prefix typed by the user (minimum 2 characters) |

Response:

```json
{
  "suggestions": ["deno", "deploy", "dependencies", "Dune CMS", "dark mode"]
}
```

Use this to build a live autocomplete dropdown as the user types:

```js
let debounce;
input.addEventListener("input", () => {
  clearTimeout(debounce);
  debounce = setTimeout(async () => {
    const q = input.value.trim();
    if (q.length < 2) return clearSuggestions();
    const { suggestions } = await fetch(`/api/search/suggest?q=${encodeURIComponent(q)}`).then(r => r.json());
    renderSuggestions(suggestions);
  }, 150);
});
```

## Query analytics

Search analytics are **off by default**, because the data is what your visitors typed. Turn them on in `system.yaml`:

```yaml
# config/system.yaml
search:
  analytics: true
```

Core then counts every `GET /api/search` query: the normalised query text (trimmed, lowercased, whitespace collapsed, at most 100 characters) and how many results it returned. No IP address or user data is kept. Only the first page of a search counts (`offset=0`), so paging through results is not a new search.

This is a set of counters, not a request log, so it stays small whatever your traffic:

- It keeps at most **2000 distinct queries**. Beyond that the least-searched query is dropped to make room, so a flood of one-off queries cannot push out the frequent ones. Counts are only approximate once more than 2000 distinct queries have been seen; the top of the list stays accurate.
- The counters live in `{runtime_dir}/search-analytics.json` in the site root. The file is rewritten at most every 30 seconds and only when something changed, and is also written when `dune serve` shuts down. A crash loses at most the last 30 seconds.
- The file is machine-local and not git-tracked (it lives in `runtime_dir`). Delete it to reset the counts.
- Each site is expected to run as one process. Several processes on the same site would each keep their own counters and overwrite each other's file. Only `dune serve` writes on shutdown; other entry points lose at most the last 30 seconds.

The admin panel exposes the summary at:

```
GET /admin/api/search/analytics
```

Requires authentication with `pages.read` permission. Plugins read the same summary through `services.search.analytics.summarize()` (see [Plugin services](/docs/extending/plugins#plugin-services)).

Response:

```json
{
  "enabled": true,
  "since": 1762300000000,
  "totalSearches": 1842,
  "topQueries": [
    { "query": "deno", "count": 142, "avgResults": 7 },
    { "query": "forms", "count": 88, "avgResults": 3 }
  ],
  "zeroResultQueries": [
    { "query": "stripe integration", "count": 12 },
    { "query": "ecommerce", "count": 7 }
  ]
}
```

`since` is the time (Unix milliseconds) of the first counted search, or `null` when there is none. With analytics off, `enabled` is `false` and the summary is empty. `zeroResultQueries` lists queries that returned no results on average — useful for discovering missing content.

## Build requirement

The search index is not built automatically in all contexts. In the standard `dune serve` / `dune dev` workflow, the index is built at startup. When using the programmatic API, call `search.build()` after the content index is ready:

```ts
const search = createSearchEngine({ pages, storage, contentDir, formats });
await search.build();  // required before calling search.search() or search.suggest()
```

Pass `customFields` (the programmatic option) to index additional frontmatter:

```ts
const search = createSearchEngine({
  pages, storage, contentDir, formats,
  customFields: ["summary", "author"],
});
await search.build();
```

## Limitations

- **In-memory only** — index is lost on restart and rebuilt fresh each time
- **No phrase matching** — `"hello world"` is treated as two separate terms
- **Published pages only** — unpublished pages are excluded from the index
- **No stemming** — "running" and "run" are distinct terms; prefix matching partially compensates

## Search UI

Dune also serves a public `/search` page that renders search results server-side. This lets visitors use search without JavaScript.

### How it works

1. A visitor opens `/search?q=deno`
2. Dune checks whether your active theme has a `templates/search.tsx` template
3. **If found** — the search template is rendered with the results injected as `searchQuery`, `searchResults`, `searchFacetCounts`, `searchSort`, `searchType`, `searchHasMore`, `searchOffset`, and `searchLimit` in `TemplateProps` (see [Templates](../themes/templates)). `searchType` accepts either a `type=` query param or the legacy `facet[subtype]=` form. `searchLimit` reflects `system.search.page_size` when set, falling back to 50 for this SSR page.
4. **If not found** — Dune falls back to a built-in standalone page with minimal styling

The standalone fallback includes inline JavaScript that debounces queries against `/api/search` and updates the result list live as the user types, without a full page reload.

### Theme integration

Add a `templates/search.tsx` to your theme to control the layout:

```tsx
import type { TemplateProps } from "@dune/core";

export default function SearchTemplate({ searchQuery, searchResults, site, Layout, ...props }: TemplateProps) {
  return (
    <Layout {...props} site={site}>
      <h1>Search</h1>
      <form action="/search" method="get">
        <input name="q" type="search" value={searchQuery ?? ""} />
        <button type="submit">Search</button>
      </form>

      {searchQuery && searchResults?.length === 0 && (
        <p>No results for "{searchQuery}".</p>
      )}

      <ul>
        {searchResults?.map((r) => (
          <li key={r.route}>
            <a href={r.route}>{r.title}</a>
            <p>{r.excerpt}</p>
          </li>
        ))}
      </ul>
    </Layout>
  );
}
```

### `getSearchUrl` helper

The [Theme SDK](../themes/theme-sdk) provides `getSearchUrl` to build links to the search page:

```ts
import { getSearchUrl } from "@dune/theme-api";

getSearchUrl("deno")               // → "/search?q=deno"
getSearchUrl("hello world")        // → "/search?q=hello%20world"
getSearchUrl("deno", "/en/search") // → "/en/search?q=deno"  (multilingual sites)
```

## Pluggable search backends

The search engine is replaceable. Two plugin hooks let plugins extend or swap it (see [Hooks](../../extending/hooks)):

- **`onSearchRecordsCollect`** — contribute extra records (with their own result `route`) to index alongside content pages. Indexed from memory, no content file needed. Fires at startup and after every rebuild; return the current set each time.
- **`onSearchEngineCreate`** — provide an alternative `SearchEngine` (e.g. a Meilisearch backend) in place of the built-in in-memory engine.

### PDF text search — `@dune/plugin-pdf`

Serves PDFs and indexes their extracted text into search. Enable from `site.yaml`:

```yaml
plugins:
  - src: "jsr:@dune/plugin-pdf"
    config:
      dir: "static/pdfs"   # directory of PDF files (default: static/pdfs)
      route: "/pdf"        # URL prefix to serve the raw file at (default: /pdf)
      linkRoute: "/issues" # URL prefix for search-result links (default: route)
      index: true          # extract + index PDF text (default: true)
```

Each PDF is served at `{route}/{filename}`. Text is indexed **one record per
extracted page** (not one per document) — a query match links straight to the
page it was found on, `{linkRoute}/{filename-without-extension}#page={n}`
(falls back to `{route}/{filename}#page={n}` when `linkRoute` is unset).
Each page record carries `subtype: "pdf"` in its facet fields, so PDF content
participates in a `type=pdf` facet filter alongside other content types. The
browser viewer is available as an auto-mounting bundle at
`/plugins/pdf/viewer.js`.

### Meilisearch backend — `@dune/plugin-meilisearch`

Replaces the built-in engine with [Meilisearch](https://www.meilisearch.com) for typo tolerance, stemming, synonyms, and a persistent index. Requires a running Meilisearch instance.

```yaml
plugins:
  - src: "jsr:@dune/plugin-meilisearch"
    config:
      url: "http://127.0.0.1:7700"   # or env MEILI_URL
      apiKey: "${MEILI_API_KEY}"      # or env MEILI_API_KEY
      index: "content"                # default: content
```

Dune indexes full page bodies (via the host's `loadText` helper) and re-syncs on content changes: with a Dune and a plugin that both support [incremental updates](#incremental-updates), a save sends Meilisearch only the pages that changed, not every document. Records injected by other plugins — including `@dune/plugin-pdf` — are indexed into Meilisearch too.

### Incremental updates

After a content change Dune works out which pages and plugin-injected records were added, changed or removed since the engines last indexed, and calls the engine's optional `update(changes)` with only those. The built-in engine, `@dune/plugin-meilisearch` and `@dune/plugin-orama` implement it; on a site of 4500 pages the built-in engine takes about 1 ms for one edited page instead of about 550 ms for a rebuild, and Meilisearch gets one request instead of every document again.

Nothing changed, nothing is called. An engine without `update()`, an engine that is failing, and one that has not built yet get the full `rebuild()` as before. If `update()` throws, the engine is marked failed like any failing engine and its retry is a full rebuild of the latest pages.

If you write a search engine plugin, `update(changes)` receives `{ pages, upsert, remove, injected: { all, upsert, remove } }` (the `SearchChanges` type in `@dune/plugin-api` 2.1):

- `pages` is the whole current index, `upsert` the pages that are new or whose index entry changed (including a page that stopped being published: drop it), `remove` the pages that are gone and the previous entry of a page whose route changed.
- Do not delete a document that a page in `pages` still needs, such as one that shares its route (language variants do).
- Records you contribute through `onSearchRecordsCollect` are handled the same way under `injected`.

### When a search backend is down

Search is secondary to serving your pages, so a backend that is unreachable does not stop the site. Engines are built independently:

- **Startup continues.** A failed engine is logged once, with the cause (`search.engine.failed engine="meilisearch" … reason="… ECONNREFUSED …"`), and marked failed. Every other engine, and the site, carries on.
- **Search falls back.** While the configured engine is failed, queries are answered by the next usable one, normally the built-in engine, which indexes the same pages. Ranking differs from the backend's, but search keeps working. If no engine can answer, `/api/search` returns `503` with `Retry-After: 30`.
- **It retries by itself.** A failed engine is retried in the background, 5 seconds after the failure and then at doubling intervals up to every 5 minutes. When it recovers, it takes over again and the log says `search.engine.recovered`.
- **You can see it.** `/health` reports `"status": "degraded"` (still HTTP 200, so the instance stays in rotation); with the [health token](../api#detailed-health-authenticated) it lists each engine's state and last error. `dune doctor --boot` warns about it too. Alert on `degraded` rather than on the HTTP status.

A failed engine that stays failed is easy to miss because the site looks fine. If you would rather block a deploy on it, make the new instance fail its health check, or stop startup outright:

```yaml
# config/system.yaml
search:
  fail_on_startup: true   # default: false
```

Startup also stops, regardless of this setting, when a plugin reports a configuration error that retrying cannot fix, such as a rejected API key.

If you write a search engine plugin: throw `SearchConfigError` (from `@dune/plugin-api`) for a failure that will not fix itself, and any other error for one that might.
