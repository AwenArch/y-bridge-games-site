# Slop check: ybridgegames.com, 5 December 2026

Checked against `~/YBridge/docs/CRAFT_STANDARD.md` (website version) before pushing the copyright change (commit `1afeac9`). Pages: home, About, Press kit, 404. Checked the local files in `docs/` (the version that will go live), served on this Mac and viewed at phone (375 px) and desktop (1440 px) sizes.

**Result: the site passes. It is not AI slop.** Nothing needs fixing before the push. Two of Zac's calls from the last check are still open (below).

## What changed since the last check (4 December)

Only three small changes:

- The 404 menu no longer marks a page as current (`6833c7d`).
- Teal is darker (`#2C7882`) so small text is readable (`6833c7d`).
- The footer copyright line on every page is now `Copyright © 2026 Y-Bridge Games LLC` (`8d57358`, `1afeac9`). The slop-reviewer said SHIP on `1afeac9`.

No images, video, fonts or logos changed.

## What passed

- **Leftovers.** None: no "lorem", "placeholder", "TODO", "FIXME", "DRAFT" or test text in the HTML or CSS, and no `ph_` files.
- **Words.** Read every line on all four pages, including image alt text and the share-preview text. No hype words from the studio list. The only names the standard flags are Kaelor and Aether, which Zac kept on 4 December. The claims still hold: open beta since 23 November 2026, free on itch.io, Windows, macOS and Linux.
- **Phone and desktop.** All four pages lay out cleanly at both sizes. Nothing runs off the side, every image loads, and Oswald and Inter load. The new copyright line shows in every footer. The 404 menu fix and the darker teal look right.
- **Image sources.** Unchanged since the last check: the two screenshots are real in-game captures, `key-art.jpg` is a render of the game's own city models, and the trailer poster was added with the real beta trailer (`8e8803f`). The logos are the studio brand kit's own files.
- **Links.** Every local file the pages point to exists. All 7 outside addresses load (itch.io page and widget, Discord, Bluesky, X, YouTube, Instagram). The Discord invite is valid and never expires (it opens the "Y-Bridge Games" server). The site's own addresses used in the share previews load.

## Zac's calls (still open from 4 December)

5. **No record of where the site's images came from.** Rule 19 asks for a credits file, and there still isn't one. Zac, please confirm where `key-art.jpg` came from. Claude can then add `CREDITS.md` at the repo root (outside `docs/`, so it isn't published).
6. **Dated content.** The screenshots are from 7 November and captioned "Work in progress". The trailer's poster still announces "Monday 23 November 2026". Neither is wrong, but both will look stale. Swap in fresh screenshots and a launch-trailer poster when they exist.

## Note

The site says the beta is free on Windows, macOS and Linux. Shardfall's beta checklist still has "Windows and Linux confirmed" open: Zac has run the game on Windows, but the Windows sync check and any Linux test are still to do. Nothing to change on the site, but keep it in mind if a tester reports a problem on either. (This check didn't open the itch.io downloads themselves.)
