# FLINS design system

The dashboard's look, written down so every page stays consistent. Source files live in
`src/flins/web/templates/_design/` and are inlined into every page by `base.html`.

## Principles
1. **Glass for the chrome, solid for the content.** The navigation bar, toolbars, the
   status pill and notices are translucent, blurred glass; buttons and chips use the glass
   tint without blur. All of it sits over a soft wallpaper. Cards that
   hold messages, tasks and tables are near-solid panels: easier to read, and cheap to draw
   (the inbox can show 100 cards and the graphics card is shared with speech recognition and
   the local AI model).
2. **Safety states are never glass.** Stop, "sending is ON", URGENT, HIGH risk and every
   destructive button are opaque and high-contrast.
3. **One accent.** System blue for actions and the current page; green, orange and red only
   for meaning (sent / done, notify, urgent / danger).
4. **Calm motion.** Hover and press only, 200 to 300 ms on one curve. No entrance animations
   (the inbox reloads every 15 s and the pairing page every 3 s).
5. **The security policy stays strict.** No web fonts, images or scripts: system fonts,
   CSS gradients, and an inline SVG icon sprite.

## Layers
| File | What it holds |
|---|---|
| `tokens.css` | every colour, space, radius, shadow and curve, light and dark |
| `base.css` | elements, the wallpaper layer, named text styles |
| `components.css` | glass, shell and tabs, cards, buttons, inputs, chips, bubbles, tables, empty states, fallbacks, narrow screens |
| `icons.html` | the icon sprite (24 px grid, 1.75 stroke, round ends) |
| `ui.html` | macros: `icon(name)`, `empty(icon, text)` |

## Tokens
- **Type:** SF Pro on Apple devices, Segoe UI Variable on Windows. Page titles 30/36
  semibold, section titles 20/28 semibold, body 16/24, small 14/20, captions 12/16.
- **Spacing:** 2, 4, 8, 12, 16, 24, 32, 40, 48, 64 px only.
- **Radius:** panels 24 (20 on phones), inner panels 16, inputs 12, buttons and chips fully
  rounded. Inner radius = outer radius minus the gap when the gap is under 32 px.
- **Colour, light:** ground `#f2f2f7`, ink `#1d1d1f`, accent `#0071e3`.
  **Dark:** ground `#000000`, ink `#f5f5f7`, accent `#2997ff`.
- **Glass:** 52 % fill, 28 px blur, 180 % saturation, a 1 px inner highlight on the top edge.
- **Curve:** `cubic-bezier(0.22, 1, 0.36, 1)`.

## Components
| Class | Use |
|---|---|
| `.glass` | any floating chrome |
| `.card`, `.card.tight`, `.card.toolbar` | content panel; compact panel; glass bar of controls |
| `.grid.two`, `.grid.stats`, `.stat` | two balanced columns; a row of big numbers |
| `.list-row`, `.when` | a line in a list, with a time column |
| `button`, `.primary`, `.danger`, `.stop` | glass capsule; filled accent; opaque destructive; solid red kill switch |
| `.chip`, `.chip.on`, `.chip.urgent`, `.chip.warn`, `a.chip` | small status labels and filter links |
| `.lvl-auto`, `.lvl-draft`, `.lvl-notify`, `.lvl-ignore`, `.urgent` | what FLINS did, by colour |
| `.bubble.me`, `.bubble.them`, `.composer` | the chat |
| `.draft`, `.draft.send` | a reply draft; one that would be sent |
| `.table` | wrapper that scrolls sideways on phones |
| `.empty` | an empty state with an icon |
| `.qr` | always white, so the code scans in dark mode |

## Accessibility and fallbacks
- Visible focus ring on every control; a "Skip to content" link; the current page is marked
  with `aria-current="page"`.
- **Reduce transparency** (Windows: Settings → Personalisation → Colours → Transparency
  effects off; macOS: Reduce transparency): glass becomes a solid frosted material and the
  wallpaper stays. Browsers without `backdrop-filter` get the same.
- **Reduce motion:** no transitions. **Increase contrast:** stronger hairlines and text.
- Phones: the menu is an icon strip that scrolls sideways, panels stack, tables scroll.

## Adding a page
`{% extends "base.html" %}`, `{% import "_design/ui.html" as ui %}`, a `page-head` with an
`h2` and a `lede`, then `.card`s. Use classes, not `style=""`; add a token before adding a
new value.
