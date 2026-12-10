# Mykola Horbunov’s personal website

This is Mykola Horbunov’s personal homepage. It introduces Mykola and links to his GitHub, LinkedIn, and email.

The site uses HTML and CSS. It has no JavaScript, runtime dependencies, or build step.

## Project structure

```text
index.html             Homepage and sharing metadata
css/index.css          Shared design tokens, theme, and homepage layout
assets/img/            Portrait, favicon variants, and social sharing image
favicon.ico            Fallback for clients that request the root favicon
```

## Run locally

From the repository root, start a static server with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8000/). Use your browser’s appearance settings or developer tools to preview both color schemes.

## Deploy on GitHub Pages

In the repository’s **Settings → Pages**, choose **Deploy from a branch**, select `master` and `/ (root)`, and save. With Pages enabled, GitHub publishes changes from that branch at [nickgorbunoff.github.io](https://nickgorbunoff.github.io/). Enable publishing after the modernization is merged so the public site opens with the updated files. The canonical URL and sharing image in `index.html` use the public site address.

## Design tokens and themes

The custom properties at the top of `css/index.css` define semantic colors for the background, text, accents, dividers, and hover states, along with system font stacks, spacing, and readable page widths. The dark theme overrides the color tokens through `prefers-color-scheme`. Both themes use the same typography and layout, and link transitions run only when the visitor allows motion.
