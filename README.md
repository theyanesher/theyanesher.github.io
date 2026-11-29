# Personal academic website

A single-page site: `index.html`, `style.css`, and the images in `images/`. Plain HTML and CSS, so there is no build step.

Layout adapted from [Jon Barron](https://github.com/jonbarron/jonbarron.github.io) and [Shivam Sood](https://shivamsood.org/).

## Preview locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Deploy

The site is served by GitHub Pages at https://theyanesher.github.io/ from the `main` branch of this repository. Pushing to `main` updates it within a minute or two.

After changing `style.css`, bump the version in `index.html` (`style.css?v=2` → `?v=3`) so browsers fetch the new stylesheet instead of a cached copy.

The page has a `noindex` tag, which keeps it out of search results. Anyone with the link can still view it.
