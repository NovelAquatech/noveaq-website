---
name: publish-noveaq-article
description: Use when adding or updating an article in the Novel Aquatech website, including converting supplied documents, placing article images, writing Mermaid diagrams, and checking the article showcase and reading page.
---

# Publish a Novel Aquatech article

This is a project-owned procedure for this repository. It applies to articles under `articles/`, not general page copy or tutorials. Work from the repository root. Do **not** commit, push, or deploy unless the user requests it.

## 1. Inspect the existing article system

- Read `src/lib/articles.ts`, `src/app/articles/page.tsx`, `src/app/articles/[slug]/page.tsx`, `src/app/articles/MermaidDiagram.tsx`, and an existing `articles/*/ARTICLE.md` before changing content or the renderer.
- Each article is discovered from `articles/<slug>/ARTICLE.md`; the public image files live separately at `public/assets/articles/<slug>/`. The URL is `/articles/<slug>`.
- Choose the next unique zero-padded numerical prefix and a descriptive lowercase hyphenated slug, e.g. `0002-monitoring-pumps-remotely`. The listing sorts slugs in descending order and features the highest slug. Confirm the intended featured article before assigning a prefix.
- No hand-edited listing entry or route registration is needed: the library reads article directories and Next.js generates the detail routes at build time.

## 2. Prepare content and metadata

Use UTF-8 Markdown in `articles/<slug>/ARTICLE.md` with this structure:

```markdown
---
title: "Monitoring Pumps Remotely"
description: "A concise, accurate summary for cards and search results."
tags: [iot]
cover: "/assets/articles/0002-monitoring-pumps-remotely/cover.png"
---

# Monitoring Pumps Remotely

A short introduction in plain language.

## What to monitor

Explain the measurement and why it matters.
```

- `title`, `description`, `tags` (an array), and `cover` are consumed by the listing and article metadata. Prefer short lowercase tags such as `iot`; do not invent dates or authors the site does not currently render.
- The page renders the frontmatter title as its `<h1>` and strips the *first leading* Markdown `# ` line from the body. Keep that line aligned with the title; use `##` and `###` for subsequent sections.
- Use normal Markdown for paragraphs, lists, emphasis, links, and GFM tables. Keep SEO notes/keyword lists out of the reader-facing body; use an accurate frontmatter title and description instead. Link internally with root-relative URLs (`/iot`, `/articles/...`), not relative paths that break under nested routes.
- When converting a document, preserve its actual prose, heading hierarchy, lists, tables, figure order, captions/qualifiers, and meaningful emphasis. Check any embedded or floating figures in context; not every file in a DOCX `word/media/` directory belongs in the article (headers and footers may have separate art). Fix transcription/layout artifacts, but do not invent facts, statistics, testimonials, or claims. Verify permissions for third-party images.

## 3. Include images

Put article images in `public/assets/articles/<slug>/` with descriptive web-safe names such as `pump-temperature-trend.png`. The cover must exist there too; it may also appear in the Markdown body if appropriate. Reference them in Markdown with absolute site paths and meaningful alt text:

```markdown
![Temperature readings rising across the afternoon](/assets/articles/0002-monitoring-pumps-remotely/pump-temperature-trend.png)
```

Place images near the paragraphs that explain them. Prefer original diagrams/screenshots from the supplied article; preserve legibility, aspect ratio, and labels. Check the image in the browser at both desktop and mobile widths. Do not link to a local filesystem path, an attachment's temporary location, or a relative `assets/...` path. For a new DOCX, inspect `word/document.xml` and its relationship IDs to match pictures with paragraphs rather than blindly uploading all media.

## 4. Write Mermaid diagrams

Convert process/flow ASCII art into fenced `mermaid` blocks. The article renderer recognises exactly `language-mermaid` and renders Mermaid on the client; a plain `text` block stays a code block. Use readable nodes, explicit branches, and an accessible title and description:

````markdown
```mermaid
flowchart TD
    accTitle: Remote pump monitoring workflow
    accDescr: Sensors send readings through a gateway to a monitoring platform, where operators investigate alerts.
    sensors["Pump sensors"] --> gateway["Gateway"]
    gateway --> platform["IoT platform"]
    platform --> alert{"Alert raised?"}
    alert -->|Yes| investigate["Operator investigates"]
    alert -->|No| continue["Continue monitoring"]
```
````

- Preserve the source diagram's sequence, branching, and caveats. Put explanatory footnotes *outside* the fence. Use quoted labels for spaces/punctuation and keep diagrams small enough to read on mobile; split large flows if needed.
- Do not paste an SVG or raw HTML instead of Mermaid source. The client component loads Mermaid and renders SVG; the initial HTML shows the source as a fallback. A successful static build **does not prove** the diagrams render in a browser: verify all diagrams actually become SVGs, and check for a visible "Diagram unavailable" fallback or Mermaid errors.
- If changing the renderer or adding a dependency, update both `package-lock.json` and `pnpm-lock.yaml`. The deployment uses pnpm with a frozen lockfile. For content-only additions, no dependency change should be needed.

## 5. Verify locally before handing over

- Check the new `ARTICLE.md`, frontmatter, slug uniqueness, image paths/alt text, and all Mermaid labels and connections. Verify all referenced images exist and render. Avoid broken relative links on the nested article URL.
- Run `npx --yes pnpm@8.15.9 install --frozen-lockfile` if dependencies changed (or in a clean checkout), then `npx --yes pnpm@8.15.9 build`. The build must list `/articles/<slug>` as a generated route. Also run `git diff --check`.
- Open `/articles` and `/articles/<slug>` locally. Check the card title, summary, cover, tag, body, tables, images, links, and navbar. Check Mermaid SVG rendering in a browser after client hydration, not merely the presence of the code fences in the server HTML.
- Report what was added and what was verified. Leave changes uncommitted unless the user explicitly asks to commit/push. If publishing is requested, the repo's `.github/workflows/production.yml` builds on `main` and checks the Vercel deployment; confirm the workflow and production URL rather than assuming a push succeeded.
