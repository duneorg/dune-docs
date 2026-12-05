---
title: "Inline Editing"
published: true
visible: true
taxonomy:
  audience: [editor, webmaster]
  difficulty: [beginner]
  topic: [admin, editing]
metadata:
  description: "Edit page content directly in the browser without opening the admin panel — hover an editable region and click ✎ Edit"
---

# Inline Editing

Inline editing lets signed-in editors edit page content directly in the public site view — no need to navigate to the admin panel, find the page, and use the full editor. Hover the title or body content and click the floating **✎ Edit** button to rename the title in place, or rewrite the body with a TipTap WYSIWYG editor that edits the Markdown source directly — with a bubble formatting toolbar, live presence, and conflict-free merging when several editors edit at once.

## Installation

Inline editing is provided by the `@dune/plugin-inline-edit` plugin. Add it to your site to enable the editing bar and all editing features.

**1. Add the plugin to `site.yaml`:**

```yaml
plugins:
  - src: "jsr:@dune/plugin-inline-edit@^2"
```

**2. Add the import to your site's `deno.json`:**

```json
{
  "imports": {
    "@dune/plugin-inline-edit": "jsr:@dune/plugin-inline-edit@^2"
  }
}
```

Without the plugin, nobody sees the bar or any edit controls on the public site.

## How it activates

Sign in as someone who may edit pages. From that point forward, every page you browse on your site gets an **editing bar** injected at the top — a thin fixed strip showing the page title and the editing controls.

Who counts as an editor: anyone holding the `admin`, `editor` or `author` role (the `pages.update` permission), signed in either through the admin panel or through the site's own login (`auth:` in `site.yaml`). **The admin panel is not required.** A site with a login and `@dune/plugin-inline-edit` and no admin plugin lets its editors edit in place, and their role decides what they may touch: authors can save only pages they created, and `.tsx` pages, `.mdx` pages and pages with `trusted_html` need a role listed in `content.allow_tsx_format`, `allow_mdx_format` or `allow_trusted_html` (each admin only by default).

No template changes needed. The bar is injected server-side into the response whenever a valid editor session is detected. It appears on the default-language pages and on all language-prefixed variants (`/de/`, `/fr/`, etc.) alike.

Log out (or clear cookies) and the bar disappears immediately — anonymous visitors never see it.

## Admin bar

The bar appears at the top of every page while you are signed in:

```
✦ DUNE  [page title]  ✎ Editing  Save  [buttons from other plugins]  username
```

| Control | Action |
|---------|--------|
| **✎ Editing / 👁 Preview** | Toggle between edit mode (outlines appear on editable elements) and preview mode (page looks exactly as visitors see it) |
| **Save** | Commits any pending edits to the page file |
| **Buttons from other plugins** | Any plugin can add buttons through the bar's `bar.actions` point. With the admin panel installed these are **✎ Edit source** (the page's full source editor in an overlay) and **Open in admin →** (the full admin editor for this page) |

## Adding pages and files from the page

The bar also adds content, without the admin panel. Each button shows when your permission allows it, for a site login and an admin session alike:

| Button | What it does |
|---|---|
| **+ Page** | Asks for a title and adds a page below the one you are viewing, as a **draft**: editors see it (marked "Unpublished"), visitors do not |
| **+ Attachment** | Stores a file beside the page and links it: at the cursor when the body editor is open, otherwise at the end of the text |
| **Publish** / **Unpublish** | Makes the page visible to everyone, or takes it back to a draft |

The 🖼 button in the body editor uploads an image and inserts it at the cursor (Shift-click pastes a URL instead).

What you may do follows your role: an **author** can add pages and add files to pages they created, an **editor** and an **admin** also remove files. Files must be of a type the site serves (see [supported file types](../../content/media#supported-file-types)); HTML and SVG only an admin can add. The size limit is `system.content.max_upload_mb` (default 25).

Adding a page is a configurable button. In the plugin's entry in `config/site.yaml`:

```yaml
plugins:
  - src: "jsr:@dune/plugin-inline-edit"
    config:
      add:
        - id: story
          label: "+ Story"
          parent: stories/default.md     # current (default) | root | a page's source path
          template: post
          frontmatter: { visible: true, date: "$today", author: "$user" }
          published: false               # false (default): a draft
        - { id: page, label: "+ Page" }
      buttons: { attachment: true, publish: true }   # false switches one off
      labels: { attachment: "+ File", publish: "Publish", unpublish: "Unpublish" }
```

In `frontmatter`, a value that is exactly `$today` (`2026-12-05`), `$now` (an ISO 8601 timestamp, UTC) or `$user` (the editor's username) is filled in when the page is created, so it is in the page's first write. Nested values are resolved too, any other text is left as written, and a value that starts with `$$` gives a literal `$`. (Needs plugin-inline-edit 3.4.0.)

A request can only choose one of these entries; it cannot send frontmatter or a parent of its own. A site whose pages do not fit "a child page" (its own fields, its own structure) writes its own routes on [`runtime.authoring`](../../extending/plugins#adding-content-from-the-site).

## Starting an edit

Editing always starts from a floating **✎ Edit** button — never by clicking the content itself. Links and other interactive elements on the page keep working normally while you browse in edit mode; hovering an editable region shows a dashed outline and the button.

## Editing the title

In edit mode, hover over the page's `<h1>` heading and click the **✎ Edit** button:

- Type to change the title
- **Enter** or clicking away saves and auto-patches the `title` frontmatter field
- **Escape** cancels and restores the original text

The save is debounced — it writes to disk after you stop typing, not on every keystroke.

## Editing the body

In edit mode, hover over the page body content and click the **✎ Edit** button:

- A floating **Save / Cancel** toolbar appears, sticky below the bar as you scroll
- A WYSIWYG editor replaces the page body — select text to see the **bubble formatting toolbar** appear above the selection
- **Save** writes the changes back to the Markdown source on disk, then reloads the page
- **Cancel** or **Escape** discards unsaved changes

Other admins editing the same page at the same time are shown in the toolbar. Their changes sync live over a WebSocket and merge without conflicts via a CRDT operating on the Markdown source.

If the sync connection is unavailable, the editor falls back to standalone mode: editing and saving still work, presence and live merging don't (the toolbar shows "offline").

### Bubble formatting toolbar

Selecting any text while the body editor is open shows a small floating toolbar just above the selection with one-click access to all common formats:

| Group | Buttons |
|-------|---------|
| Inline | **B** Bold · *I* Italic · ~~S~~ Strikethrough · `` ` `` Inline code |
| Headings | H₁ · H₂ · H₃ |
| Blocks | • Bullet list · 1. Ordered list · ☐ Task list · ❝ Blockquote · {} Code block |
| Insert | 🔗 Link · 🖼 Image · ⊞ Table |

Active marks highlight in the toolbar so you can see at a glance what formatting applies at the cursor. Clicking an active button toggles it off.

**Link and Image** switch the toolbar to a URL input field. Type or paste the URL and press Enter (or click ✓) to apply; press ← to cancel and return to the formatting buttons. For links, if the cursor is already inside a link the current href is pre-filled. The ✕ button removes the link without leaving the input view.

**Table** inserts a 3×3 table with a header row at the cursor position.

All content round-trips through the Markdown source losslessly — `[text](url)`, `![alt](url)`, GFM table syntax, and `- [ ] task` checkboxes are preserved exactly as written.

## What is editable

| What | How identified | Edit behaviour |
|------|---------------|----------------|
| Page title | First `<h1>` on the page | Contenteditable in place, auto-saves on blur |
| Body content | The element your theme marks with `data-dune-body` | WYSIWYG with bubble toolbar, floating Save/Cancel, live collab |

The body is **never auto-detected** — the theme must mark the element wrapping the rendered markdown body with `data-dune-body` (the starter theme does). This is intentional: a wrong guess (for example treating a blog listing's post cards as body content) would write template-generated HTML back into the page's Markdown source on save. If your theme doesn't mark a body element, body editing is simply unavailable for that page and a hint is logged to the browser console.

To exclude an `<h1>` from title editing (e.g. a site logo rendered as `<h1>`), add `data-dune-no-edit` to it.

See [Inline editing in themes](themes/inline-editing) for the theme author's side of this contract.

## Explicit inline editing with marker components

For precise control — specific frontmatter fields, typed field markers — themes can use the marker components from `@dune/core/ui/editable` in their templates.

See [Inline editing in themes](themes/inline-editing) for how to use `EditableText`, `EditableMarkdown`, and the other marker components.

## Limitations

- **Body editing requires theme support.** The theme must mark the body element with `data-dune-body` (or render the `EditableMarkdown` marker component). Themes that don't are read-only for body content.
- **One page at a time.** The inline editor operates on the currently viewed page. There is no cross-page or bulk editing.
- **An editing role is required.** The bar and all editing controls are invisible to anonymous visitors and to signed-in users without the permission to edit pages (a plain `member`, for instance).
- **Concurrent edits merge at the Markdown level.** Simultaneous edits to different parts of a page merge cleanly; two editors rewriting the exact same sentence at the same moment merge character-wise, which can need a quick proofread.
- **Image insertion requires a URL.** The toolbar does not include a media uploader — paste the URL of an already-hosted image. Upload via the admin media panel first if needed.
