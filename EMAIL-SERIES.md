# Counseling Email Series (Westfield State)

A page for browsing the Westfield State Counseling Center email series one email at a time.

- **Files:** `public/emails/`
- **Locally:** `npm run dev`, then open http://localhost:5173/Clear30/emails/
- **Live:** after `npm run deploy` (GitHub Pages), at `https://gmi-asher.github.io/Clear30/emails/`
- **Private preview:** https://claude.ai/artifact/JZXdNK2i6E6KxwcWmQpYm3

Vite copies everything in `public/` into the build as-is. The email pages have no build step and no JavaScript.

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The viewer: sidebar, Prev/Next, "N of 27" counter, arrow-key navigation, phone dropdown. |
| `Series-Brief.html` | "Start here": goals, senders, audiences, open decisions. |
| `Final-*.html`, `General-*.html`, `Style-B/D-*.html`, `Cannabis-*.html` | The 15 current emails. |
| `Research.html`, `Inbox.html`, `Main.html`, `Style-C-Call-script.html`, `Both-3-First-visit.html` | Archive: research, subject lines, blank template, style experiments. |
| `Anxiety-*.html`, `Both-1/2-*.html`, `Depression-*.html` | Archive: the six first-round drafts. |
| `assets/*.jpg` | The two photos the emails use. |

Each email is one self-contained HTML file, 600px wide, with inline CSS and animated SVG. They were converted from a design-canvas export, and the converted pages match the originals pixel for pixel.

## Editing

- **Change an email:** edit its `.html` file directly.
- **Add, remove, reorder or retitle an email in the sidebar:** edit the `G` array near the bottom of `index.html`. Each entry is `[hash-id, file, title, audience, height, send-timing]`.
- **Group notes and the archive section:** also in `index.html`.

## Known content issues (fix before anything is sent)

1. **Cannabis 3 "Habit check"** (`Cannabis-3-Check-in.html`): the "To unwind" row links to a placeholder, `href="BREATHING_LINK"`.
2. **"Same-day drop-in hours":** the first-round drafts and `Main.html` (the blank template) say this, and the project's own notes say it's wrong. The current emails say "call early and ask for a same-day session" instead.

## Putting it on clear30.org (not done yet)

This repo publishes to `gmi-asher.github.io/Clear30/`. Its `vite.config.js` has `base: '/Clear30/'`. clear30.org is hosted somewhere else.

- **Subdomain (e.g. `emails.clear30.org`):** clear30.org's DNS needs a CNAME record pointing to `gmi-asher.github.io`, and the repo's Pages settings need that custom domain. A custom domain serves this repo from `/`, so `base` would change to `'/'`. That also moves the confirmation page to the subdomain's root. Decide on that first, or give the emails their own repo.
- **Through whatever runs clear30.org:** upload the contents of `public/emails/` as a folder, if the platform accepts raw HTML files.
