<div align="center">

# Lily for Mahla

**A bouquet of lilies made from four hundred thousand points of light.**

*A small, hand-built WebGL gift — no images, no models, no libraries. Every petal is math.*

<br>

[![Live](https://img.shields.io/badge/open%20the%20gift-%E2%9C%BF%20live-f59ab6?style=for-the-badge&labelColor=2b0a1d)](https://tsshack.github.io/lily-for-mahla/)
&nbsp;
![WebGL](https://img.shields.io/badge/WebGL-1.0-ffe3cf?style=for-the-badge&labelColor=2b0a1d)
&nbsp;
![Size](https://img.shields.io/badge/one%20file-~30%20KB-f7b9cc?style=for-the-badge&labelColor=2b0a1d)
&nbsp;
[![License: MIT](https://img.shields.io/badge/license-MIT-f3a8c0?style=for-the-badge&labelColor=2b0a1d)](LICENSE)

<br>

<img src="assets/preview-desktop.jpg" alt="A bouquet of crimson stargazer lilies tied with a satin bow, beside the name Mahla in flowing script" width="100%">

</div>

<br>

## ✿ The idea

Some flowers wilt in a week. This one is rebuilt, grain by grain, every time it is opened.

*Lily for Mahla* is a single HTML page that grows a bouquet of stargazer lilies out of a cloud of drifting particles. The petals breathe, the pollen floats, a satin bow holds the stems together, and her name is written slowly behind it all in a hand-lettered script.

<table>
<tr>
<td width="62%" valign="top">

### What happens when it opens

1. A single soft seed of light pulses in the dark.
2. **Mahla** is written across the page, stroke by stroke.
3. Hundreds of thousands of grains spiral in from nowhere and settle into petals, stems, leaves and ribbon.
4. Golden pollen begins to rise, and the bouquet keeps gently breathing for as long as the page is open.

### Touch it

| | Desktop | Phone & tablet |
|---|---|---|
| **Tilt the bouquet** | move the mouse | drag a finger, or tilt the phone |
| **Send a breeze** | click | tap |
| **Move the light** | follows the pointer | follows your finger |
| **Pause** | <kbd>Space</kbd> | — |

</td>
<td width="38%" valign="top" align="center">

<img src="assets/preview-mobile.jpg" alt="The bouquet on a phone, with the name above it" width="100%">

</td>
</tr>
</table>

<br>

## ✿ How it is made

Nothing here is drawn or modelled by hand. The whole bouquet is generated procedurally at load time from a fixed seed, so it is the same bouquet every time.

- **Petals** are parametric surfaces. Each one sweeps a curved spine out of the flower's heart, then adds width, a central crease, twist, and two layers of ruffle along the edges. Colour is painted from crimson at the vein to blush at the rim, with a golden nectar throat and over a hundred dark freckles per petal.
- **Points, not triangles.** Each surface is sampled into tens of thousands of coloured grains. Every grain stores its surface normal, so lighting, satin sheen and highlights are computed live in the vertex shader and follow the viewer's hand.
- **Fine hairs** along the petal edges are short line segments whose tips sway independently.
- **Threads** — faint lines strung between nearby surfaces — take their colours from the petals they join and slowly shimmer.
- **Motion** comes from layered sine-flow fields in the shader: a slow breathing sway, a finer ripple, and per-grain shimmer. A tap briefly strengthens the wind.
- **The bow** is built from the same machinery: a band around the stems, two loops, a knot, and two tails with V-cut ends.

Everything — scene building, shaders and interaction — lives in one dependency-free [`index.html`](index.html).

<br>

## ✿ Built to travel

- **Responsive.** On wide screens the name sits beside the bouquet; on phones and tablets it rests above it. Framing, point size and density adapt to every aspect ratio.
- **Light on phones.** Small and touch-first screens get roughly half the particles and slightly larger grains, so it stays smooth.
- **Gentle by default.** Respects `prefers-reduced-motion`, pauses automatically in background tabs, and still shows the name if WebGL is unavailable.

<br>

## ✿ Run it locally

It is a single static file. Open `index.html` in any modern browser, or serve the folder:

```bash
git clone https://github.com/TssHack/lily-for-mahla.git
```

```bash
cd lily-for-mahla && python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

<br>

## ✿ Make it your own

| To change | Look for |
|---|---|
| The name | the `<span>Mahla</span>` element and the page `<title>` |
| The handwriting | the Google Fonts link and `.name span { font-family }` |
| Petal colours | the `C` palette object in the script |
| Which bouquet grows | the seed `let _s = 20261110` |
| Flower placement | the `F`, `wilt` and `bud` entries in `buildScene()` |
| Ribbon colour | `C.ribbon` and `C.ribbonShade` |

<br>

## ✿ Author

Designed and developed by **Ehsan Fazli** — [ehsanfazli.ir](https://ehsanfazli.ir) · [@TssHack](https://github.com/TssHack)

## ✿ Credits

Handwriting set in [Great Vibes](https://fonts.google.com/specimen/Great+Vibes) by Robert Leuschke (TypeSETit), and the small Persian hint in [Vazirmatn](https://fonts.google.com/specimen/Vazirmatn) by Saber Rastikerdar — both under the SIL Open Font License, served by Google Fonts.

## ✿ License

Released under the [MIT License](LICENSE).

<br>

<div align="center">

<sub>made with care by <a href="https://ehsanfazli.ir">Ehsan Fazli</a>, for Mahla ✿</sub>

</div>
