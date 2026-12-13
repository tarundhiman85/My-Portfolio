# Tarun Dhiman — Portfolio

Backend, Cloud & AI Engineer portfolio built with [Astro](https://astro.build), GSAP and Lenis.

## Develop

    npm install
    npm run dev        # http://localhost:4321
    npm run build      # outputs ./dist

## Deploy (Netlify)

- Connect the repo: build command `npm run build`, publish directory `dist` (already set in `netlify.toml`).
- Or drag-and-drop the prebuilt `dist` folder onto Netlify. The contact form uses Netlify Forms (`data-netlify`), so it works once deployed.

## Content

All text lives in the components under `src/components` (About, Laurels, Experience, The Stack, Work, footer, ECHO chat). The résumé PDF is `public/Tarun-Dhiman-Resume.pdf`.

## Credit & license

Design adapted from the portfolio by Vasudutt Pareek (itself based on work by Antoine Wodniack) ([Vasudxtt/portfolio](https://github.com/Vasudxtt/portfolio)), licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — see `LICENSE.md`. Content, colours, fonts and imagery have been replaced; non-commercial use only.
Fonts: Anton, Instrument Serif, JetBrains Mono (SIL OFL, self-hosted).
