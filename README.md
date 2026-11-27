# About me

Diego Toharia’s small personal homepage: https://deigote.com/

Plain HTML and CSS. No build, JavaScript, packages, external fonts or tracking.

## Edit and preview

Edit `index.html` for the biography, links and projects; `styles.css` for presentation.
`assets/` holds the original photograph, 128px section icons (shown at 64px) and favicon.
The Split layout keeps all content in the right half on desktop; the photo narrows
first and disappears below 650px. Work and life stack below 480px.
The small link icons are inline SVG symbols in `index.html`. Fonts come from the visitor’s system.

Open `index.html` directly, or preview with:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit http://127.0.0.1:8000/. Check a desktop and a narrow mobile viewport, keyboard
focus, every link and local asset before publishing.

## Publish

GitHub Pages serves the root of `master`. Push a commit to `master` to publish;
`.nojekyll` disables Jekyll. No Actions workflow or compilation is needed.

The old Groovy/Docker generator, legacy fonts and unused icons are in Git history.
The custom domain is `deigote.com` (`CNAME`). DNS stays at OVH: the apex A
records point to GitHub Pages and `www` is a CNAME to `deigote.github.io`.
GitHub redirects `www` to the apex. `about-me/index.html` preserves the old path
with an immediate HTML redirect to the homepage. Mail and other DNS records
are managed separately and must be preserved.
