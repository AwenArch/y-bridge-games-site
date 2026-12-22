# Slop check: ybridgegames.com, 21 December 2026

Checked against `~/YBridge/docs/CRAFT_STANDARD.md` (website version) before publishing the skip link fix (commit `173d6a3`). Pages: home, About, Press kit, 404. Checked the local files in `docs/` (the version that will go live), served on this Mac and viewed at phone (375 px) and desktop (1440 px) sizes.

**Result: the site passes.** Nothing needs fixing before the push. Two of Zac's calls from earlier checks are still open (below).

## What changed since the last check (5 December)

One line in `css/style.css`: the "Skip to content" link keeps its ivory text on hover. Before, it turned ink on an ink background and disappeared. The slop-reviewer said SHIP. No words, images, video, fonts or logos changed.

## What passed

- **The fix.** Hovered over the link on the home page in a browser: ivory text on ink. All four pages use the same style file.
- **Leftovers.** No "lorem", "placeholder", "TODO" or "FIXME" in the HTML or CSS, and no `ph_` files.
- **Words.** Read every line on all four pages, including alt text and page descriptions. No hype words from the studio list. Kaelor and Aether are names Zac has kept.
- **Phone and desktop.** Screenshots of the top of every page at both sizes, plus further down the home page, look right. At phone size, no page runs off the side and no image is broken.
- **Image sources.** No image files changed since the last check.
- **Links.** Every local file and page anchor exists. All 7 outside addresses load (itch.io page and widget, Discord, Bluesky, X, YouTube, Instagram).

## Zac's calls (still open from 4 December)

5. **No record of where the site's images came from.** Rule 19 asks for a credits file. Zac, please confirm where `key-art.jpg` came from, then Claude can add `CREDITS.md` at the repo root.
6. **Dated content.** The "Work in progress" screenshots and the trailer poster announcing "Monday 23 November 2026" are the same files as before. Swap in newer ones when they exist.
