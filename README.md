# Analogue Touch

The website of **Analogue Touch**: free audio plugins, rebuilt after analog machines, made with the
help of an AI. It lives at https://analogue-touch.github.io

The site is a pixel-art studio control room, on a single page. You move around by clicking the
machines: the camera travels to them. The work notebook on the side table keeps the installation
steps, the method and the logbook. The site is in French and in English ([English version](https://analogue-touch.github.io/en/)).

## The plugins

| Plugin | Status | Code and downloads |
|---|---|---|
| Grand-mère, a semi-modular synthesizer | Beta | [analogue-touch/grandmere](https://github.com/analogue-touch/grandmere) |
| Reine Mère, a second synthesizer | In progress, not released yet | coming |

All of them are free and open source. If you'd like to give something back, you can leave a tip on my
Ko-fi page, "Touf - Analogue-touch".

## Run the site locally

Open a terminal in this folder:

```sh
python -m http.server 8000
```

Then open http://127.0.0.1:8000.

## How it's made

One page, no dependencies. The scene is drawn by programs (a room set up in 3D, then projected at
960 × 540), and the camera moves are images rendered in advance. `dc-autonome.js` connects the page
markup to its values.

`index.html` is generated, and the generator isn't in this repository, so please don't send pull
requests against it: [open an issue](https://github.com/analogue-touch/analogue-touch.github.io/issues)
instead, and I'll fix it at the source.

## Problems and questions

- A problem with a plugin: [open an issue on the plugin's repository](https://github.com/analogue-touch/grandmere/issues).
- A problem with the site (a typo, a broken link, a display bug): open an issue here.

## Licenses

- The code (`index.html`, `dc-autonome.js`, `404.html`): [GNU AGPL v3](LICENSE).
- The images in `assets/` and the texts: [CC BY-SA 4.0](LICENSE-ASSETS.md).
- The audio demos in `assets/` are renders of the plugins themselves and follow the same terms as the images.

## Credits

Made by Touf. The code and the images are made with Claude, an AI (by Anthropic); I listen to the
sound and read the texts.

The machines these plugins are modeled on belong to their makers. This project is not affiliated
with them.

*Lire en français : [README.fr.md](README.fr.md)*
