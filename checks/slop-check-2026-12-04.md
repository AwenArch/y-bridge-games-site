# Slop check: ybridgegames.com, 4 December 2026

Checked against `~/YBridge/docs/CRAFT_STANDARD.md` (website version). Pages: home, About, Press kit, 404. Checked the live site at phone (375 px) and desktop sizes, plus the files in `docs/`.

**Result: the site passes. It is not AI slop.** There are two small fixes and a few decisions for Zac below.

## What passed

- **Original design.** The "Field Manual" style is built from the studio brand: Oswald and Inter, ivory and ink, the crest, numbered sections, and "Plate" and "Fig." captions. It has none of the template look (no gradient banner, feature boxes, emoji icons or stock photos).
- **Real content only.** `aelari-city.jpg` and `swarm-hive.jpg` are real in-game screenshots. `key-art.jpg` is a 3D render of the game's own city models. There are no stock photos, AI images, made-up quotes or made-up numbers.
- **Claims are true.** "A full campaign" in the trailer: all three acts are built (Shardfall 0.9.0). The platforms (Windows, macOS, Linux) and the beta date (23 November 2026) match the plan.
- **Words.** Short and plain. None of the hype words on the studio list.
- **Leftovers.** None: no placeholder text, TODOs or `ph_` files.
- **Links and files.** Every local file exists. All 12 outside links load (itch.io, Discord, Bluesky, X, YouTube, Instagram).
- **Phone and desktop.** All four pages lay out cleanly at both sizes.
- **Accessibility.** Every content image has alt text. Links are underlined, so they don't rely on color alone. Body text contrast is 13:1.

## Fix (small): both fixed the same day

Fixed on 4 December 2026. The 404 menu no longer marks a page. Teal is now `#2C7882` (4.6:1), which looks almost the same.

1. **The 404 page menu underlines "Shardfall"** as if you were on that page (`docs/404.html`, `aria-current="page"`). Remove it.
2. **Teal text is slightly too light for small text.** Teal `#2F7F8A` on ivory is 4.19:1. Small text needs 4.5:1. This affects body links and small labels ("01", "PLATE I"). A slightly darker teal would pass. Large headings are fine as they are. Teal is a brand color, so this is Zac's call.

## Zac's calls

Decided on 4 December 2026: item 3, the site now uses `Copyright © Y-Bridge Games LLC`. Item 4, Kaelor and Aether stay; they are listed in Shardfall's Identity section. Items 5 and 6 are still open.

3. **The copyright line** reads `© 2026 Y-Bridge Games LLC.` The studio rule is `Copyright © Y-Bridge Games LLC`. Should the site match the rule?
4. **"Kaelor" and "Aether"** match the studio standard's list of generic fantasy names ("Kael", "Aether-anything"). They are Shardfall's own lore, so the choice is Zac's:
   - Keep them and list them under "words we use" in Shardfall's Identity section.
   - Or rename them.
5. **No record of where the site's images came from.** Rule 19 asks for a credits file. Zac, please confirm where `key-art.jpg` came from. Claude can then add `CREDITS.md` at the repo root (outside `docs/`, so it isn't published).
6. **Dated content.** The screenshots are from 7 November and captioned "Work in progress". The trailer's poster still announces "Monday 23 November 2026". Neither is wrong, but both will look stale. Swap in fresh screenshots and a launch-trailer poster when they exist.
