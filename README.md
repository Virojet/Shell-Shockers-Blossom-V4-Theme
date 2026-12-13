<div align="center">

<img src="./icon.svg" width="96" alt="">

# Shell Shockers — Blossom V4 Theme

**Blossom V3, rebuilt for today's [Shell Shockers](https://shellshock.io): black and pink menus over cherry blossom art, a pink HUD and "You blossomed" kill messages.**

<br>

[![Install Blossom V4](https://img.shields.io/badge/Install_Blossom_V4-one_click-f9b5b5?style=for-the-badge&logo=tampermonkey&logoColor=white)](https://raw.githubusercontent.com/Virojet/Shell-Shockers-Blossom-V4-Theme/main/Shell-Shockers-Blossom-V4.user.js)

[![Version](https://img.shields.io/badge/version-4.0.12-5b1730?style=flat-square)](./Shell-Shockers-Blossom-V4.user.js)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](./LICENSE)
[![Installs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fabacus.jasoncameron.dev%2Fget%2Fvirojet-blossom-v4%2Finstalls&query=%24.value&label=installs&color=2ea44f&style=flat-square)](#privacy)

</div>

---

## Install

1. **Get Tampermonkey** for your browser: [Chrome](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) · [Edge](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd) · [Firefox](https://addons.mozilla.org/firefox/addon/tampermonkey/) · [Opera GX & others](https://www.tampermonkey.net/) (or use [Violentmonkey](https://violentmonkey.github.io/))
2. **[Click here to install Blossom V4](https://raw.githubusercontent.com/Virojet/Shell-Shockers-Blossom-V4-Theme/main/Shell-Shockers-Blossom-V4.user.js)**, then press **Install** on the page that opens
3. **Reload [shellshock.io](https://shellshock.io)**

> [!TIP]
> **Theme not showing?** Chrome, Edge, Brave and Opera need one extra switch: open your browser's **Extensions** page → **Tampermonkey** → **Details** → turn on **Allow User Scripts**. Then reload the game. [Step by step for each browser](https://github.com/Virojet/Shell-Shockers-Better-Hud-Mod#allow-user-scripts)

## What's new in 4.0.12

- Restyled the game 1.2 **Friends List**: names no longer vanish on white rows. Rows are dark glass in two shades with a wine header, the friend-code panel matches, and the selected tab and status icons stay readable.

## What's new in 4.0.11

- Covers all 77 Shell Shockers mirror domains with the same `@match` list as Better HUD.
- Crosshair Mod's own dialogs, toasts and tooltip (when it runs without Better HUD) get the Blossom look too.

## What's new in 4.0.10

- Kept the **Pinned Match Stats** card (`#ssb-pinned-stats`) layout untouched (no extra stat boxes or decorative lines) and applied only Blossom V4 colors, dark header strip, cherry blossom artwork background, and matching white border/shadow to fit right beside Challenges and Change Your Weapon.

## What's new in 4.0.9

- Redesigned the **Pinned Match Stats** card (`#ssb-pinned-stats`) on the pause menu with frosted dark-cherry glass stat tiles, crisp rose borders, metric top accents (Kills / Deaths / KDR + KotC row), and a frosted header bar with blush-pink framing rules over the Blossom V4 artwork.

## What's new in 4.0.8

- Fixed the real cause of partial/missing theming on reloads: Shell Shockers injects `style.min.css` and its Vue `<style>` tags inside `<body>` after `<body>` is created, so `#blossom-v4-style` now observes `<body>` and stays positioned after every sibling stylesheet on every reload.

## What's new in 4.0.7

- Matched the **Pinned Match Stats** card (`#ssb-pinned-stats`) and pause-screen volume controls (`#mod-volDisplay`, `.mod-vol-slider`, `#resetVolBtn`) directly to the **Challenges** and **Change Your Weapon** panels (crisp white frame, black Blossom V4 drop shadow, continuous cherry blossom artwork, white shadowed headings, pink slider thumb, and dark-wine Reset Volume button).

## What's new in 4.0.6

- Styled the Crosshair Profiles mini-tiles and Gallery previews (`.ch2-mini-tile`, `.ch2-gallery-mini-preview`) with Blossom V4's dark-wine glass and rose border instead of sky blue.

## What's new in 4.0.5

- Fixed Blossom V4 occasionally failing to apply after a page reload (handles late `readyState`, `<body>` creation/replacement, and `pageshow` so the stylesheet always settles after `<head>`).
- Themed Better HUD's **Pinned Match Stats** card on the pause/respawn screen with Blossom V4's rose border, dark-wine glass, and matching K/D/KDR colors.

## What's new in 4.0.4

- Full **Better HUD** visual compatibility: MODS, CROSSHAIR, Match History / Stats, dialogs, toasts, tooltips and the changelog now use matching dark-wine glass, crisp blossom-white text and sakura-rose accents instead of teal and orange.
- Fixed the active MODS / CROSSHAIR tab label contrast and added the stylesheet version attribute so Better HUD's Other Mods page displays the installed version.
- Added all 77 official Shell Shockers mirror domains to `@match`.

## What's new in 4.0.3

- Selected text now uses a blossom-pink highlight with dark wine text, fixing the white-on-white selection in menus and text fields.

## What it changes

- **Home screen and menus** get the cherry blossom art behind everything, black and pink tabs, and dark text fields.
- **Popups** use the blossom art too: settings, game options, help, sign-in, private games, the tutorial and more.
- **Inventory and shop** tiles show the art, while premium, limited and VIP items keep their own colours so you can still tell them apart. The VIP club is themed too.
- **The loading screen** shows the blossom art with a pink loading bar.
- **In game** you get a pink crosshair, health bar, hard-boiled ring, streak rewards and chat.
- **Kill messages** read "YOU BLOSSOMED" and "YOU WERE BLOSSOMED BY".
- **Team colours stay the same**, so you can still tell teams apart.

## New since V3

- Works with the game's current menus and HUD. V3's rules for the old kill box, streak counter and shield no longer matched anything.
- Readable everywhere: no more white text on white or light pink in fields, dropdowns and buttons.
- Every menu checked, including ones V3 never reached: the VIP club, Twitch drops, Chick'n Winner, the tutorial, server ping bars and pinned chat.
- Loads at document start, so there's no flash of the normal look, and it no longer renames your browser tab.

## Good to know

- It's cosmetic only: it adds one stylesheet and runs no other code than the anonymous install count described under [Privacy](#privacy). It **updates by itself** through Tampermonkey.
- The background art and kill-streak picture load from [Foggier01/Blossom-V3-Fix-by-Foggier](https://github.com/Foggier01/Blossom-V3-Fix-by-Foggier), the same images Blossom V3 used. Nothing about you is sent anywhere.
- Works with [Better HUD](https://github.com/Virojet/Shell-Shockers-Better-Hud-Mod) (your crosshair settings still win) and shows up in the Mod Menu under Theme. Use one theme at a time, or the colours mix.
- To turn it off, switch it off in Tampermonkey and reload the game.

## Privacy

- **Install count:** the first time it runs, one anonymous hit goes to a public counter ([Abacus](https://abacus.jasoncameron.dev)) so the installs badge above stays current. No settings, names or IDs. It's sent once per browser; the `ssBlossomV4-install-counted` key in site storage remembers it.

## Credits

- **Blossom V2 and V3** by ThatOneGuySS: the original theme, colours, art and "blossomed" kill messages
- **Art hosting** by Foggier01 (Blossom V3 Fix)
- **V4** by Virojet

## License

[MIT](./LICENSE)
