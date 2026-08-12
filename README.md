# Denis Turac — Personal Brand Site

A single-page personal brand site for Denis Turac: yoga teacher, breathwork and
meditation guide, world traveler, and music creator from Bratislava, Slovakia.

Everything lives in `index.html` — markup, styles, and behaviour. No build step,
no dependencies. Open the file in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # → http://localhost:8000
```

## Sections

Hero → About → The System (4 pillars) → Music → Testimonials → Contact → Footer,
with a sticky nav and smooth anchor scrolling between them.

## Design

| Role | Token | Value |
| --- | --- | --- |
| Primary | `--forest` | `#14351f` deep forest green |
| Secondary | `--brown` | `#6b4227` warm earthy brown |
| Accent (fills) | `--red` | `#c72c22` |
| Accent (text on cream) | `--red-ink` | `#a81f17` |
| Accent (text on green/brown) | `--red-bright` | `#ff6f5e` |
| Ground | `--cream` | `#f7f2e7` off-white |

Type: **Fraunces** for display headlines, **Inter** for body (Google Fonts).
Motion: scroll-triggered fade/slide via `IntersectionObserver`, fully disabled
under `prefers-reduced-motion`.

Contrast was checked against WCAG AA — every text/background pair on the page
clears 4.5:1 (headline-size pairs clear 3:1). If you change a red, re-check it;
red on green and red on brown are the pairs that break first, which is why there
are three reds instead of one.

## Placeholders to replace

All marked with `PLACEHOLDER` or `TODO` comments in `index.html`:

- **Hero background** (`.hero__bg`) — swap the gradient for a full-bleed travel
  photo, and update the `aria-label` on that element to describe it.
- **Portrait** (`.portrait`) — replace the block with an `<img>` plus real alt text.
- **Music** — three `.track` cards point at `#music`; aim them at real
  SoundCloud/Spotify URLs. The `.embed` box is where a player `<iframe>` goes.
- **Testimonials** — three placeholder quotes, names, and locations.
- **Social links** — Instagram, YouTube, SoundCloud `href="#"` in the footer.
- **Open Graph image** — `og-image.jpg` (1200×630) and the `denisturac.com`
  canonical/OG URLs in `<head>`.

## Contact form

There is no backend. Submitting the form composes a `mailto:` to
`denis.turac@gmail.com` and hands off to the visitor's email client. To take real
submissions, point the `<form>` at a form service (Formspree, Basin, a serverless
function) and drop the `submit` handler at the bottom of the file.
