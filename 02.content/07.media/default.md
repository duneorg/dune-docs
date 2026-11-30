---
title: "Media & Images"
published: true
visible: true
taxonomy:
  audience: [editor]
  difficulty: [beginner]
  topic: [content, media]
metadata:
  description: "Working with images, files, and co-located media"
---

# Media & Images

In Dune, media files live next to the content that uses them. No media library, no upload forms — just files in folders.

## Co-located media

Place images, PDFs and other [media files](#supported-file-types) directly alongside your content:

```
content/02.blog/01.hello-world/
├── post.md              # your content
├── cover.jpg            # hero image
├── diagram.png          # an illustration
├── presentation.pdf     # a downloadable file
└── screenshots/
    ├── step-1.png
    └── step-2.png
```

Reference them with plain relative paths in your Markdown:

```markdown
![Cover photo](cover.jpg)
![Step 1](screenshots/step-1.png)
[Download the slides](presentation.pdf)
```

Dune resolves these to the correct served URLs. The files stay right next to the content that uses them — easy to find, easy to manage, easy to version control.

## Who can fetch a file

A co-located file follows the pages that own it: those in its folder, or else in the nearest parent folder that has pages. The same rules apply to the page address, `/content-media/` and static builds.

- **Unpublished pages:** their files answer `404` to visitors. This includes a `published: false` folder used to hold shared files, and the files of a modular section whose parent is unpublished. In a folder shared by several pages, one live page keeps the files public. A signed-in editor who may view the draft gets them; authors only for pages they created.
- **Gated pages:** a visitor needs access to every owning page, as on [gated content](/docs/authentication/content-gating). A file that no page owns follows `site.auth.default_roles`.
- **Never served:** page sources, metadata sidecars, dot files, anything in a `_drafts` folder, and symlinks that lead outside the content directory.

## Media metadata

Attach metadata to any media file with a YAML sidecar:

`cover.jpg.meta.yaml`:
```yaml
alt: "A sunset over the mountains"
credit: "Photo by Jane Doe"
title: "Mountain Sunset"
focal_point: [50, 30]
```

The metadata is available in templates for rendering proper alt text, image credits, and smart cropping.

### Sidecar naming

The sidecar file name is always `{filename}.meta.yaml`:

| Media file | Sidecar file |
|------------|-------------|
| `cover.jpg` | `cover.jpg.meta.yaml` |
| `diagram.png` | `diagram.png.meta.yaml` |
| `document.pdf` | `document.pdf.meta.yaml` |

## Co-located HTML embeds

Co-located `.html` files can be embedded as iframes in your content. This is useful for interactive demos, standalone data visualisations, or any self-contained HTML document you want to display inline.

Place the HTML file alongside your post and reference it with a relative `<iframe src>`:

```
content/02.blog/01.my-post/
├── post.md
└── chart.html       ← standalone HTML file
```

```markdown
<iframe src="./chart.html" width="100%"></iframe>
```

Dune rewrites the relative src to the correct absolute URL and the file is served with the proper `text/html` content type.

### Automatic height synchronisation

When Dune serves a co-located HTML file, it automatically injects a small script that reports the document height to the parent frame. The parent page receives this message and resizes the iframe to fit the content exactly — no fixed `height` attribute needed, no scrollbars.

The resizing is reactive: if the iframe content changes size (e.g. due to a window resize), the height is updated automatically.

### Requirement: trusted_html

Iframes require `trusted_html` to be enabled (editable by admins by default), since the HTML sanitiser strips `<iframe>` tags by default. Set it at the page or site level:

```yaml
# In post frontmatter (page level)
trusted_html: true
```

```yaml
# In config/site.yaml (site level — applies to all pages)
trusted_html: true
```

A complete example:

```markdown
---
title: "My Post"
trusted_html: true
---

Here is the interactive chart:

<iframe src="./chart.html" width="100%"></iframe>

The chart shows...
```

## Supported file types

Dune serves a co-located file at the page's address when its extension is one of these:

**Images:** `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.avif`, `.svg`

**Video and subtitles:** `.mp4`, `.webm`, `.mov`, `.vtt`, `.srt`

**Audio:** `.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac`

**Documents:** `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.odt`, `.ods`, `.odp`, `.rtf`, `.txt`, `.epub`

**Calendars and contacts:** `.ics`, `.vcf`

**Other:** `.zip`, `.csv`, `.json`, `.html`

Anyone who can see the page can fetch these files, linked or not. Keep private notes out of content folders.

### Adding file types

List further extensions in `config/system.yaml`:

```yaml
content:
  extra_media_types: ["dwg", "gpx"]
```

Adding a type publishes **every** file of that type under the content folder, so check what is there first.

Added types are served as `application/octet-stream`: a browser downloads them. In a static build, your web host chooses the content type.

These cannot be added: page sources (`.md`, `.mdx`, `.tsx`), YAML, scripts and program code, HTML and XML variants, configuration, key and database files (`.env`, `.toml`, `.pem`, `.key`, `.db`, `.sqlite`), and temporary or backup files. A file of an added type is also not served if its name starts with a dot or has such an extension inside it, as in `default.md.old`. Dune logs `config.media_type_rejected` for an entry it refuses.

The admin panel's media upload accepts built-in types only. Add a file of an added type to the content folder directly.

## In TSX content pages

TSX content pages access media through the `media` helper prop:

```tsx
export default function Page({ media }: ContentPageProps) {
  return (
    <article>
      <img src={media.url("hero.jpg")} alt="Hero" />
      <p>Credit: {media.get("hero.jpg")?.meta.credit}</p>

      {media.list().map((file) => (
        <img key={file.name} src={file.url} alt={file.meta.alt || file.name} />
      ))}
    </article>
  );
}
```

The `media` helper provides:

| Method | Returns | Description |
|--------|---------|-------------|
| `media.url(filename)` | `string` | URL to serve the file |
| `media.get(filename)` | `MediaFile \| null` | Full file object with metadata |
| `media.list()` | `MediaFile[]` | All media files for this page |

## Image processing

Dune can resize, crop, and convert images on the fly. Add query parameters to any image URL:

```
/blog/post/cover.jpg?width=800&format=webp
```

### Parameters

| Param | Alias | Description |
|-------|-------|-------------|
| `width` | `w` | Target width in pixels |
| `height` | `h` | Target height in pixels |
| `quality` | `q` | Output quality 1–100 (default: 80) |
| `format` | `f` | Output format: `jpeg`, `png`, `webp`, `avif` |
| `fit` | — | Resize mode: `cover` (default), `contain`, `fill`, `inside`, `outside` |
| `focal` | — | Focal point for `cover` crop as `x,y` percentages — e.g. `50,30` |

### Example URLs

```
# Resize to 800px wide, keep aspect ratio
cover.jpg?width=800

# Resize and convert to WebP
cover.jpg?width=800&format=webp

# Thumbnail at 320×240, crop from top-center
cover.jpg?width=320&height=240&fit=cover&focal=50,20

# Keep size, convert and compress
cover.jpg?format=webp&quality=60
```

### Allowed sizes

Width and height values must match one of the sizes in `system.images.allowed_sizes` (default: 320, 640, 768, 1024, 1280, 1536, 1920). Requests outside this list return `400`. This protects against resize attacks.

### Caching

Processed images are cached on disk (`.dune/cache/images/`) and served with a one-year `immutable` cache header. The first request processes the image; all subsequent requests are served from cache.

## Best practices

**Name files descriptively.** `cover.jpg` is better than `IMG_3847.jpg`. File names appear in URLs.

**Use folders for groups.** If a page has many screenshots, put them in a `screenshots/` subfolder.

**Add alt text.** Either in the Markdown `![alt text](image.jpg)` or in the `.meta.yaml` sidecar. Screen readers and SEO need it.

**Keep files near content.** Resist the urge to create a global `images/` folder. Co-location makes content portable — move a folder and everything comes with it.
