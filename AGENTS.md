# Keep it simple

This is Diego Toharia’s personal homepage, served by GitHub Pages at
https://deigote.com/ from the root of `master`.

- Edit `index.html`, `styles.css` and `assets/` directly. There is no build step.
- Do not introduce frameworks, package managers, generators, JavaScript, analytics
  or external font requests for a static page that does not need them.
- Preserve the photograph behind the content and the original work/personal icons.
  Keep link icons small, colorful, consistent inline SVGs. Use system fonts.
- Keep all content in the right half on desktop. The photo yields width first;
  hide it below 650px and reflow the content for narrow screens. Keep the nickname
  beside the name when it fits, with natural wrapping on phones.
- Keep the biography short. Professional facts should agree with Diego’s CV;
  the local source is `../cv/Diego Toharia - CV (English).tex` when available.
  Never copy private contact details from the CV into the public site.
- Projects are a short list: title, one-line description, direct link.
- Use relative local asset paths so both `file://` and the domain root work.
- Preserve `CNAME` and the legacy `about-me/index.html` redirect.
- Maintain accessible names for icon links, visible keyboard focus, semantic
  headings and readable responsive layouts.
- Preview with `python3 -m http.server 8000 --bind 127.0.0.1`. Check desktop and
  mobile widths, keyboard navigation, links and asset loads after changes.
- Publish only when requested: commit and push to `master`; GitHub Pages serves
  it directly. Do not change DNS or custom-domain settings without instruction.
