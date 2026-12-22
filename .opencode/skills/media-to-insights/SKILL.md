---
name: media-to-insights
description: Turn any YouTube video, YouTube Short, article URL, or book into a beautiful HTML "insights page" or book review styled like the hub's seth-godin-insights.html page, and register it in a knowledge hub. Use when the user gives a content URL (YouTube/video/short/Shorts/article/blog/long-read), or asks to review/summarize a book, and wants key insights, takeaways, notes, a summary page, or a reusable note added to their Business-Knowledge/personal notes site.
---

# media-to-insights

Produce polished HTML notes pages (styled exactly like the hub's
`seth-godin-insights.html` page) from a single content URL or book, and add
them to the user's knowledge-hub library. The workflow mirrors the pipeline
used to build the existing "Seth Godin — The Art of Quitting" page: fetch the
real source content, read it in full, distill faithful insights, render a
styled HTML page from the bundled template, register it in the right listing
page, then commit and push.

Knowledge-hub default repo: `/Users/nicubagiu/Projects/YT-Business-knowledge/Business-Knowledge`
(hosted on GitHub Pages at `https://niba-tech.github.io/Business-Knowledge/`).

### Checkpoint/resume

On startup the skill checks for an existing `.checkpoint.json` in the working
directory. If found, it loads the saved state and resumes from the next step,
skipping already-completed work. The checkpoint contains:

- `step` — which step was last completed (1=fetched, 2=read, 3=distilled, 4=built, 5=registered)
- `transcript_text` — partial transcript text if step < 3
- `insights` — distilled insights if step < 4
- `url` and `title` — the source URL and title, so the skill can identify
  what to resume

If no checkpoint exists, the skill proceeds from Step 1 as normal.

## Rules of quality (non-negotiable)

1. **Never fabricate content.** Insights, quotes, and claims must come from
   what was actually read/heard — not from general knowledge about the author.
   If the transcript is ambiguous, say so rather than inventing a quote.
2. **Read the whole source before writing anything.** For video, read the
   entire timestamped transcript (chunk it in sections if long — thousands of
   lines is normal and expected). For articles, read the whole text.
3. **Be faithful and undistorted** — summarize, don't paraphrase away meaning,
   and flag obvious transcript errors (auto-captions garble names/terms).
4. **Exclude** podcast intros, subscribe asks, and ad reads from the insights.
5. **Every key insight gets a real quote** where the source has one.
6. **Every page must include concrete applications** ("do it today" steps),
   not just abstract takeaways.

## Style contract (non-negotiable — applies to every new video OR book page)

Every page added to the hub must look identical in style to the canonical
reference page `seth-godin-insights.html` (live at
`https://niba-tech.github.io/Business-Knowledge/seth-godin-insights.html`).

- **Shared CSS only.** Link `<link rel="stylesheet" href="assets/css/style.css">`.
  Never inline a `<style>` block or add page-specific CSS. The same
  Fraunces + Inter Google Fonts `<link>` goes in every page `<head>`.
- **Same page skeleton.** Sticky `<nav>` immediately after `<body>`, then
  `<header class="hero">` (kicker, `h1` with italic `<em>` second line, `.sub`,
  `.meta` chips, `.hero-art` with `.glass` caption), then stacked
  `<section id="...">` blocks each starting with `.s-head` (`.tag` + `h2`),
  then `<footer>` with `.wrap.foot-grid`.
- **Sticky nav + anchors.** Every page has the nav:
  `#tldr` (The Takeaway), `#insights` (Key Insights), `#apply` (Apply Today),
  `#quotes` (Quotes). Add a link for any extra section you add (e.g.
  `#framework`, `#ai`) and always give the matching `<section>` an `id`.
- **Hero art is 16:9.** Thumbnails/covers are 1280×720. Video pages embed the
  thumbnail as a base64 data-URI; book pages use a relative
  `assets/img/books/<slug>-cover.svg` (or `.jpg`).
- **Components.** Detail pages use `.card` (insight cards with `.num`),
  `.step` (applications with `.n` and `.when`), `.quote` (with `<cite>`),
  `.stat` (with `.v` and `.l`), `.tldr`, `.frame`, `.ai-panel`, `.stats`.
  Listing pages use `<a class="tile">` — never `.card` — and never the
  `.cover` modifier class.
- **Relative links only** (`seth-godin-insights.html`, `assets/img/...`) so
  everything works under the GitHub Pages `/Business-Knowledge/` sub-path.
- **Banding is automatic.** The hub CSS styles `section:nth-child(odd)`; do
  not add inline background colors or section wrappers to fight it.

## Step 1 — Identify the source and output location

Ask for (or derive) the URL, then classify it.

### Checkpoint/resume support

A checkpoint file `.checkpoint.json` in the working directory stores progress
so the skill can resume later if AI tokens are exhausted or the process is
interrupted. On startup the skill checks for an existing checkpoint and
automatically resumes from the last saved step.

Checkpoint steps:
1. **fetched** — content (captions/markdown) has been downloaded
2. **read** — full transcript/article text has been read/extracted
3. **distilled** — insights have been generated
4. **built** — HTML page has been constructed
5. **registered** — page has been added to the hub

If a checkpoint exists with step < 5, the skill will skip completed steps
and resume from the next one. The checkpoint also stores the partial
transcript text and any insights distilled so far, so no work is lost.

| Source | Fetch method |
| --- | --- |
| YouTube video / Short | yt-dlp captions (below) |
| Article / blog / long-read | `WebFetch` (format `markdown`). If the article is paywalled or the fetch returns junk, try `curl -sL` and strip HTML, or report back to the user. |
| Book | Use the book text/notes the user provides (EPUB/PDF/markdown) or public excerpts via `WebFetch`; read it fully. If you only have the user's notes/limited excerpts, limit the review to what is actually available and never invent content. |

Working directory: put intermediate files in a new per-source working folder
(e.g. the hubs repo folder by default, or a scratch dir like
`/var/folders/rz/trfwjzhs1675w4lchtmvnlrc0000gn/T/opencode` when the user just
wants a preview without publishing).

Publishing target: the knowledge-hub repo
(`/Users/nicubagiu/Projects/YT-Business-knowledge/Business-Knowledge`) by default. If it isn't a git
repo or doesn't exist, clone it first:
`git clone https://github.com/niba-tech/Business-Knowledge.git`. Ask the user
if there's any doubt about where the file should live.

## Step 2 — Fetch the content

### YouTube videos and Shorts (yt-dlp)

yt-dlp is installed via pipx: `~/.local/bin/yt-dlp`. Use it in this order:

1. Probe: `~/.local/bin/yt-dlp --skip-download --print "%(title)s | %(uploader)s | %(duration_string)s | %(upload_date)s" "<URL>"`. Repair the URL to a clean watch URL (`https://www.youtube.com/watch?v=<id>`) if needed. Shorts work identically.
2. Check caption availability: `~/.local/bin/yt-dlp --skip-download --list-subs "<URL>"`.
   - Prefer a **manual** track (e.g. `en` English) over auto (`en-orig`), and English over other languages. If no English, use the best available or ask the user.
3. Download subs only:
   `~/.local/bin/yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "<lang>" --sub-format "srt" -o "<workdir>/video.%(ext)s" "<URL>"`
4. Convert to clean timestamped text with the bundled helper:
   `python3 <skill_base>/scripts/srt_to_text.py <workdir>/video.en.srt`
   This writes `video.en.txt` (`[HH:MM:SS] text`) and `video.en_plain.txt`.
5. Download a thumbnail for the page:
   `~/.local/bin/yt-dlp --skip-download --write-thumbnail -o "<workdir>/thumb.%(ext)s" "<URL>"`, then convert to a web-safe JPEG with `sips -s format jpeg -s formatOptions 85 thumb.webp --out thumb.jpg`.
6. Gather page metadata (title, uploader, view/like/comment counts, URL) via `--print` for the HTML hero chips.

### Articles (WebFetch)

Fetch to markdown, save the extracted body to `<workdir>/source.md`, and read
it fully. If there are multiple pages or long-form material, chunk the reading.
Grab the article title, author, publication, publication date, and page URL
for the hero chips.

---

## Step 3 — Read the entire source

Read the full content before writing. For long videos (multi-hour), read the
transcript in sequential chunks — do not stop early. For very large content,
note word-count and make sure you have seen the ending, not just the opening.

For **Shorts** (< ~3 min): content is thin by nature. Produce a compact page —
takeaway, the 3–6 real ideas, applications, a couple quotes. Do not pad.
If a Short genuinely has no substance, say so in the page instead of inflating.

---

## Step 3 — Save checkpoint after reading

After reading the full transcript (YouTube) or article (Article), save a
checkpoint so progress is preserved if the process is interrupted or AI tokens
are burned. The checkpoint stores the transcript text read so far and marks
the step as "read".

## Step 4 — Distill

Structure your thinking before building the page:

- **The one-paragraph takeaway** — the single shift in perspective the source
  creates.
- **The mental model / framework** — the recurring structure the author uses
  to explain the world, made explicit.
- **Key insights** — the distinct, non-overlapping big ideas (typically 5–14
  for a long podcast, 3–6 for an article). Each with a real quote.
- **Evidence / data** the source cites (keep the actual numbers).
- **Concrete applications** — "do this today" actions with rough time-boxes.
- **Quotes worth keeping** — punchy, self-contained lines.

---

## Step 4 — Save checkpoint after distillation

After distilling insights, save a checkpoint with the generated insights and
mark the step as "distilled". This allows resuming later even if AI tokens
are exhausted — the skill will load the saved insights and continue from
Step 5 (building the HTML page).

## Step 5 — Build the HTML page (video / article)

Copy the bundled template
`<skill_base>/templates/insights-template.html` to
`<hub>/<slug>-insights.html` and replace every `{{TOKEN}}`.

The template already links the hub's shared stylesheet (`assets/css/style.css`),
carries the sticky `<nav>` (`#tldr`, `#insights`, `#apply`, `#quotes`), and has
matching `<section id="...">` anchors. Keep all of that intact so the page
matches `seth-godin-insights.html`.

Slug rules: honest, `kebab-case`, descriptive (e.g. `seth-godin-insights`).

Filling the tokens:

- `{{KICKER}}` — e.g. `Processed with yt-dlp · Full transcript read · Distilled notes`
- `{{HERO_TITLE_1}}` / `{{HERO_TITLE_EM}}` — a two-line headline; line 2 italic (`<em>`).
- `{{HERO_SUB}}` — 1–2 sentences on what the source is and what the page gives you.
- `{{HERO_CHIPS}}` — `<span class="chip">` items: source platform, view/like
  counts, published date, runtime.
- `{{THUMB_SRC}}` — 1280×720 (16:9) base64 data-URI (inject with the python
  one-liner in the template comment) so the file is fully self-contained. Resize/
  crop the thumbnail to 16:9 first (`sips --resampleHeightWidth 720 1280 ...`).
  For articles without a suitable image, drop the `.hero-art` block entirely.
- `{{GLASS_TITLE}}` / `{{GLASS_AUTH}}` — title + channel/publication overlaid on the thumbnail.
- Body tokens (`{{TLDR_*}}`, `{{INSIGHT_*}}`, `{{STEP_*}}`, `{{QUOTE_*}}`,
  `{{STAT*_*}}`, `{{SOURCE_*}}`, `{{DISCLAIMER}}`) — fill from your distillation.
  **Copy the component blocks** (`.card`, `.step`, `.quote`, `.stat`) to the
  number needed, then delete the placeholder example blocks. Remove sections
  that don't apply (e.g. `.stats` if the source cites no data) and remove the
  matching nav link for any section you delete.

Page flow to follow where it fits the source (see the template's comment
block for the full recipe and the shallow-source variant).

Self-containment checklist:

- [ ] Thumbnail embedded as a 1280×720 (16:9) base64 data-URI (or `.hero-art` removed)
- [ ] Page links the shared `assets/css/style.css` (no inline `<style>`)
- [ ] Sticky `<nav>` present and every `href="#..."` matches a `<section id="...">`
- [ ] Only other external dependency is the optional Google Fonts `<link>` (degrades gracefully)

## Step 5B — Build a book review page (books)

Copy `<skill_base>/templates/book-review-template.html` to
`<hub>/<slug>-book-review.html` (e.g. `atomic-habits-book-review.html`) and
replace every `{{TOKEN}}`. Keep the shared CSS link, sticky nav, and section
ids exactly as the template has them.

Filling the tokens:

- `{{PAGE_TITLE}}` — `Book Title — Book Review`
- `{{KICKER}}` — e.g. `Book Review · Full review generated`
- `{{HERO_TITLE}}` / `{{HERO_AUTHOR}}` — book title, author in `<em>`.
- `{{HERO_SUB}}` — 1–2 sentences on what the book is and what the review covers.
- `{{HERO_CHIPS}}` — `<span class="chip">` items: `Book Review`, `by <Author>`, year.
- `{{COVER_SRC}}` — relative path `assets/img/books/<slug>-cover.svg` (or `.jpg`).
- `{{COVER_ALT}}`, `{{GLASS_TITLE}}`, `{{GLASS_AUTH}}` — cover alt text and the
  caption overlaid on the cover (title + author).
- Body tokens (`{{TLDR_BODY}}`, `{{STAT*_*}}`, `{{INSIGHT_NUM}}`,
  `{{INSIGHT_TITLE}}`, `{{INSIGHT_BODY}}`, `{{APPLY_INTRO}}`, `{{STEP_NUM}}`,
  `{{STEP_TITLE}}`, `{{STEP_BODY}}`, `{{STEP_WHEN}}`, `{{QUOTE_TEXT}}`,
  `{{QUOTE_CITE}}`, `{{SOURCE_LABEL}}`, `{{DISCLAIMER}}`) — fill from the book
  content. Copy the `.card` / `.step` / `.quote` blocks as needed; renumber
  `.num` and `.n`.

Cover art rules (match the existing covers in `assets/img/books/`):

- 1280×720 (16:9), full-bleed, dark background with the gold accent line,
  book title and author only — no inner rounded frame and no extra
  "BOOK REVIEW" kicker text (it duplicates the tile badge and looks nested).
- SVG is the default (valid, tiny, crisp); only use JPEG if you have real art.

## Step 6 — Register it in the hub

Register the new page on the matching library listing page. Tiles are
`<a class="tile">` cards inside `<div class="tiles">`; plain `class="tile"`
only — never add the `cover` modifier class.

### Media → `<hub>/media-reviews.html`

1. Copy the whole `<a class="tile">` block of the latest entry.
2. Change: `href` → the new slug, image reference (`assets/img/<slug>.jpg` — **copy the thumbnail into `<hub>/assets/img/`** with `cp <workdir>/thumb.jpg <hub>/assets/img/<slug>.jpg`), the `.tile-badge` label, the `.tile-meta` date/source line, the tile `<h3>` title, the 1–2 sentence `<p>` blurb, and the `.tile-go` label.
3. Paste it inside `<div class="tiles">` **before the `<div class="coming">`** divider so all media tiles stay grouped together.

### Books → `<hub>/books-reviews.html`

1. Copy the whole `<a class="tile">` block of the latest entry.
2. Change: `href` → `<slug>-book-review.html`, image reference → `assets/img/books/<slug>-cover.svg` (or `.jpg`), `.tile-badge` → `Book → Review`, `.tile-meta` → year/date + author (`<span><b>2026</b></span><span>· Author Name</span>`), tile `<h3>` → book title, `<p>` → 1–2 sentence review blurb, `.tile-go` → `Read the review`.
3. Paste it inside `<div class="tiles">` **before the `<div class="coming">`** divider.

### Rules for both listing pages

- The hub uses **relative links** (`seth-godin-insights.html`, `assets/img/...`) so it works under the GitHub Pages sub-path — never use absolute GitHub URLs.
- Keep the `<div class="coming">` placeholder below the newest real tile.
- Newest entries go at the top of the `.tiles` grid.

## Step 7 — Verify

- Open the relevant listing page (`media-reviews.html` or `books-reviews.html`) locally (`open` on macOS) and click through to the new page; confirm the thumbnails render, the tile links resolve, and every `<nav>` link scrolls to a real section.
- Confirm the page HTML parses: tag balance check optional but quick (`python3 -c "import re;html=open('<page>').read();[print(t,len(re.findall(r'<%s[\s>]'%t,html)),len(re.findall(r'</%s>'%t,html))) for t in ['section','div','blockquote','footer','nav','header']]"`).
- Confirm the page links `assets/css/style.css` and has no inline `<style>`: `grep -n 'style.css\|<style' <page>`.
- After pushing, poll the live URL with a cache-buster (`?v=$RANDOM`) until the new content appears, then tell the user to hard-refresh if they still see the old look.

## Step 8 — Commit & push

Working tree is a git repo (the hub). Only commit after verification, and only if the user asked to publish (default: yes for the hub workflow; confirm first if the intent is ambiguous):

```
cd <hub>
git add -A
git commit -m "Add <Title> insights page"
git push
```

Push uses the user's stored keychain credential (osxkeychain + GitHub PAT); if a push errors with `could not read Username`, remind the user: `git config --global credential.helper osxkeychain`, then `git push` and enter `nicubagiu` with their token as the password. GitHub Pages auto-rebuilds on push — the new page is live at `https://niba-tech.github.io/Business-Knowledge/<slug>-insights.html`.

## Troubleshooting

- **No JavaScript runtime warning from yt-dlp** — harmless; captions still download.
- **No captions available** for a video: tell the user; optionally fall back to
  `WebFetch` of a transcript if one exists, or skip with a clear message.
- **`pip` refuses the install** (externally-managed Homebrew Python) — never
  use `--break-system-packages`. Use pipx/venv as the original install did.
- **GitHub Pages stale** — pushing `main` triggers a rebuild; there is no CI
  file in this repo, Pages deploys from the `main` branch `/ (root)`.