# Sunny Barn Farm: landing page

The coming-soon page for [Sunny Barn Farm](https://github.com/hamzav888/farmgamedemo). One static page,
no build step and no outside requests: open `index.html`, or host the folder on any static host.

```
index.html     the whole page (HTML, CSS and a little JavaScript)
img/           the still of the farm (farm-day.jpg) and the share image (og.jpg, 1200 x 630)
sprites/       the small pictures, drawn by the game's own art code
sfx/           the few recordings the three cards play (cow, tractor horn, cheer, fireworks)
fonts/         Fredoka, the game's typeface (SIL Open Font License, fonts/OFL.txt)
icons/         favicon and the header icon
CREDITS.md     credits for the recordings, music, narrator and font
vercel.json    cache headers, for hosting on Vercel
```

## Run it

```bash
python3 -m http.server 8090
```

then open <http://localhost:8090/>.

## Host it

On Vercel: import this repository, framework preset **Other**, no build command, output directory the
repository root. Every push to `main` then redeploys.

Once the site has its address, put the full URL in the `og:image` tag near the top of `index.html`
(`https://<your address>/img/og.jpg`), because most link previews ignore a relative one.

## Where things come from

This page used to live in the game's repository under `landing-page/`. The sprites, the still, the font,
the icons and the recordings are copies of the game's own files. The sprites are rendered from the game's
art code by `tools/make-sprites.html` in the game repository. The share image is a 1200 x 630 capture of
`index.html?og`.
