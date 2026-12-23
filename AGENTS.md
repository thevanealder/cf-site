# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this is

A small static website, hosted on Cloudflare Workers (static assets) from this Git repository. The owner adds pages over time by describing what they want to an AI agent.

- Plain HTML and CSS. No framework, build step, package manager or dependencies.
- `public/` is the web root. Everything inside it is publicly accessible.
- Files outside `public/` (such as this one) are not meant to be served.

## Structure

```
public/
  index.html   /        Landing page: a single playful line, "Curious, are we? :P"
  linea.html   /linea   Interactive line animation about "Megan's Present": a character who keeps switching it back to "NO" (SVG, GSAP from cdnjs)
  megan-present-26/index.html   /megan-present-26   The present: "Italian", a page-turning book (cover, dedication, 12 chapters) about pronunciation
  oluja.html   /oluja   Croatian song lyrics beside an English translation, with language notes
  present.html /present  Countdown to 2026-12-24 22:00 CET, then "open your present"; links to linea.html before that
AGENTS.md               This file
CLAUDE.md               Imports this file for Claude Code
```

Keep this tree up to date when you add, rename or remove a page.

## Deployment

- The repository is synced with a Cloudflare Worker named `site`, live at https://site.the-vane-alder.workers.dev/. Treat a push to `main` as publishing to the live site.
- Commit or push only when the owner asks.
- Cloudflare serves `public/name.html` at `/name`. Use the extensionless form in links.

## Adding a page

1. Create `public/<name>.html`, using a short, lowercase, hyphenated name. It becomes the URL.
2. Make it a self-contained file with its CSS in a `<style>` block. There are no shared stylesheets or scripts.
3. Start from the `<head>` and color variables of an existing page. `oluja.html` is the reference for content pages, `index.html` for minimal ones.
4. Do not link to it from `index.html` or other pages unless asked. The landing page intentionally has no navigation.
5. Update the tree under "Structure".

## Design conventions

Follow these unless the owner asks for a different look for a particular page.

| Token      | Light     | Dark      |
|------------|-----------|-----------|
| `--bg`     | `#f6f3ee` | `#17191c` |
| `--text`   | `#26282b` | `#e4e1da` |
| `--accent` | `#8a5a44` | `#c99a7e` |

- Light and dark themes follow the system setting through `prefers-color-scheme`.
- Serif for body text and headings: `"Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif`.
- System sans-serif for small uppercase labels.
- Calm, typographic style: generous spacing, a faint accent gradient at the top, short thin accent rules as ornaments.
- Responsive, with the viewport meta tag. `oluja.html` switches to one column at 720px.
- System fonts only. Do not add external fonts, CDNs, analytics or JavaScript unless asked.

## Content rules

- Use the owner's text exactly as given. Do not rewrite, "correct" or re-translate it unless asked. This includes lyrics, translations and personal notes.
- Keep non-English characters (č, ć, š, ž, đ) intact, with `<meta charset="utf-8">`.
- Set the `lang` attribute to the page's main language.
- The whole site is hidden from search engines. Every page must include `<meta name="robots" content="noindex">` in its `<head>`. Do not add a `robots.txt` that blocks crawling, because crawlers would then never see the tag.

## Previewing

```sh
python3 -m http.server 8000 --directory public
```

Open `http://localhost:8000/oluja.html`. The local server needs the `.html` extension; the live site does not. Check both light and dark themes and a narrow (mobile) width.
