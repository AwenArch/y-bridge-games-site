# ybridgegames.com: rules for Claude

The Y-Bridge Games studio website: plain HTML and CSS in `docs/`, served by GitHub Pages from the `main` branch. Pages: `index.html`, `about.html`, `press.html`, `404.html`. Styles are in `docs/css/style.css`; fonts and logo in `docs/brand/`. The current look is the "Field Manual" style built around Shardfall art.

## Working with Zac

- Zac is new to programming. Keep each change small and explain it in plain language: what changed, where, and why.
- Pushing to `main` publishes the site. Ask Zac before every push.

## Craft (no AI slop)

Follow the studio standard in `~/YBridge/docs/CRAFT_STANDARD.md`. Y-Bridge releases no AI slop, and that includes this site.

- **Original design only.** The site is designed for Y-Bridge from the studio brand. No templates, theme kits, UI-library default looks or copied layouts. Watch for the template look listed in the standard (gradient hero, three feature cards with icons, frosted glass, stock photos).
- **Zac makes the design calls.** For a new page or a redesign, show two or three distinct directions first and let Zac pick.
- **Real content only:** real screenshots, footage, art, numbers and links. No stock photos, AI images, or made-up quotes, reviews or player counts.
- **Words in Zac's voice:** no hype words. Claude drafts, marks it `DRAFT`, and Zac approves.
- **Accessible:** colorblind-friendly colors, never color alone, readable text, alt text on every image, works without heavy scripts.
- Before each push, run the standard's slop check for the website: leftovers, every word, screenshots of every page at phone and desktop sizes, image sources, and every link. Save the result as `checks/slop-check-<date>.md` (outside `docs/`, so it isn't published).

## Copyright

Use `Copyright © 2026 Y-Bridge Games LLC`.
