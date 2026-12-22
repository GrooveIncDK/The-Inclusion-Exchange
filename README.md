# The-Inclusion-Exchange

Website for The Inclusion Exchange, **theinclusionexchange.uk** (set in `CNAME`), hosted on GitHub Pages.

## Structure

Static site with no build step.

- `index.html`: the site on one page, with its styles and script inside the file
- `privacy.html`: privacy notice
- `assets/images/`: image files
- `indexOLD.html`, `testOLD.html`: earlier versions, not linked from the site. `assets/css/style.css` belongs to `indexOLD.html`

## Contact form

The form on `index.html` is sent through Formspree. If the form's fields or the provider change, update `privacy.html` as well.

## Run locally

There is no build step. From the repo folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.
