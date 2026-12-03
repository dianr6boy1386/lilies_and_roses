<div align="center">

# Gothic Lilies & Roses

**An interactive, GPU-rendered gothic bouquet — monochrome lilies, blood-red roses, and a heartbeat.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?logo=html5&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-point%20cloud-990000?logo=webgl&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

*amor vincit omnia* — love conquers all.

</div>

---

## About

**Gothic Lilies & Roses** is a single-file WebGL artwork. A bouquet of black-and-white lilies is joined by four deep red roses, all drawn as hundreds of thousands of procedurally generated points. The whole bouquet breathes, ripples and swirls around your cursor like a hand drifting through smoke.

No frameworks, no build step, no external assets — just one HTML file.

## Features

- **Gothic monochrome lilies** — high-contrast black-and-white shading with hard side-lighting, dark veins, speckles, stamens and fine hairs.
- **Four procedural red roses** — golden-angle petal spirals, folded centres, curled rims and a velvet sheen, in a deliberately dark blood-wine red.
- **Mouse-reactive flow** — move your cursor and the bouquet stirs, rotates slightly and swirls around the pointer.
- **Romantic atmosphere** — a crimson glow behind the flowers, drifting rose petals that scatter away from the cursor, rising embers, and a gentle heartbeat pulse in the roses and glow.
- **Fully procedural** — every petal, thorn, leaf and stem is generated in code from a seeded random generator, so the artwork is identical on every load.
- **Zero dependencies** — runs offline in any modern browser with WebGL.

## Getting Started

1. Download or clone this repository.
2. Open `gothic-lilies-and-roses.html` in a modern browser (Chrome, Edge, Firefox, Safari).

That's it — no server or installation required.

```bash
git clone https://github.com/dianr6boy1386/lilies_and_roses.git
cd lilies_and_roses
# then just open the file in your browser
```

## Controls

| Action | Result |
| --- | --- |
| Move the mouse / touch | Stirs the bouquet and swirls the petals around your cursor |
| `Space` | Pause / resume the animation |

## Customization

### Change the message at the bottom of the screen

The text displayed at the bottom of the page lives in a single `<div>` on **line 24** of `gothic-lilies-and-roses.html`:

```html
<div class="cap">amor vincit omnia</div>
```

Replace the text inside the `div` with any message you like:

```html
<div class="cap">your message here</div>
```

The current message, *amor vincit omnia*, is Latin for **"love conquers all."** To remove the message entirely, delete that line.

You can restyle the text (font, size, colour, glow) in the `.cap{...}` rule in the `<style>` block near the top of the file.

### Other things to tweak

- **Rose placement, size and openness** — edit the `roses` array inside `buildScene()`.
- **Rose colour** — edit the `RC` palette (`deep`, `mid`, `bright`, `sheen`) near the top of the script.
- **Heartbeat speed** — change the `1.6` (seconds per beat) in the `heartbeat()` function.
- **Number of drifting petals / embers** — change the `length` values of the `rp` and `em` arrays.

## Browser Support

Requires a browser with WebGL support. Performance depends on your GPU; on lower-end devices, reduce the point counts in `addRose` and `addPetal` for a smoother frame rate.

## Author

**Dyan Ahmadi**

## License

This project is licensed under the [MIT License](LICENSE) — Copyright © 2026 Dyan Ahmadi.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
