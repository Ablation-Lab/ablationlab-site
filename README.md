# ablationlab.org

The Ablation Lab website: static pages, plain HTML, CSS and a little JavaScript, with no build step. Hosted on GitHub Pages.

- `index.html`: the home page (apps carousel, Claude skills and research). Its styles and script are inline; the app and skill icons are in `assets/icons/`. App and skill details live in two lists (`APPS` and `SKILLS`) near the top of the script.
- `classic/index.html`: the previous single-page site, kept at ablationlab.org/classic/. No JavaScript; styles in a `<style>` block in its `<head>`.
- `councils/index.html`: the Evolving Review Councils overview page.
- `domains/index.html`: the domain enquiries page.
- `assets/`: logo, icons (app and skill icons in `assets/icons/`), Open Graph images (`og-image.png` for the site, `og-councils.png` for the councils page) and self-hosted fonts (Inter and JetBrains Mono, both under the SIL Open Font License; licences in `assets/fonts/`).
- `_source/`: the Open Graph image's source and render script. GitHub Pages' Jekyll build skips folders starting with `_`, so it isn't published.
- `CNAME`: the custom domain.

To preview locally, run `python -m http.server` in this folder and open http://localhost:8000.

Not affiliated with Anthropic.
