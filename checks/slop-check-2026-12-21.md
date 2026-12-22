# Slop check: ybridgegames.com, 21 December 2026

Checked against `~/YBridge/docs/CRAFT_STANDARD.md` (website version) before publishing the skip link fix (commit `173d6a3`). Pages: home, About, Press kit, 404. Checked the local files in `docs/` (the version that will go live), served on this Mac and viewed at phone (375 px) and desktop (1440 px) sizes.

**Result: the site passes.** Nothing needs fixing before the push. One of Zac's calls from earlier checks is still open (below).

## What changed since the last check (5 December)

One line in `css/style.css`: the "Skip to content" link keeps its ivory text on hover. Before, it turned ink on an ink background and disappeared. The slop-reviewer said SHIP. No words, images, video, fonts or logos changed.

## What passed

- **The fix.** Hovered over the link on the home page in a browser: ivory text on ink. All four pages use the same style file.
- **Leftovers.** No "lorem", "placeholder", "TODO" or "FIXME" in the HTML or CSS, and no `ph_` files.
- **Words.** Read every line on all four pages, including alt text and page descriptions. No hype words from the studio list. Kaelor and Aether are names Zac has kept.
- **Phone and desktop.** Screenshots of the top of every page at both sizes, plus further down the home page, look right. At phone size, no page runs off the side and no image is broken.
- **Image sources.** No image files changed since the last check.
- **Links.** Every local file and page anchor exists. All 7 outside addresses load (itch.io page and widget, Discord, Bluesky, X, YouTube, Instagram).

## Zac's calls (from 4 December)

5. **No record of where the site's images came from.** Done later the same day: Zac confirmed the key art's source and approved the images and trailer. See `CREDITS.md`.
6. **Dated content.** The "Work in progress" screenshots and the trailer poster announcing "Monday 23 November 2026" are the same files as before. Swap in newer ones when they exist.

---

# Second check, same day: footer outline and menu label

Checked before publishing two small accessibility fixes. All four pages were served from `docs/` on this Mac.

**Result: the site passes.** The slop-reviewer said SHIP.

## What changed

- **Footer links** get an ivory outline when reached with the keyboard. The teal one was 2.85:1 on ink, and 3:1 is needed. Ivory is 13.14:1.
- **The "Shardfall" menu link** on the home page is now labelled `location` instead of `page` for screen readers, because it jumps to a section. It looks the same.

## What passed

- **The fixes.** Tabbed through the footer links in a browser: the ivory outline shows. The teal underline still shows under Shardfall, About and Press on their own pages.
- **Leftovers.** No "lorem", "placeholder", "TODO" or "FIXME", and no `ph_` files.
- **Words and images.** None changed since the check above, so they were not read again line by line.
- **Phone and desktop.** Screenshots of the top of every page at 375 px and 1440 px look right. At phone size no page runs off the side. The big "Shardfall" title also fits at 320 px.
- **Links.** Every local file and page anchor exists, and every outside address loads.

Not tested with a screen reader.
