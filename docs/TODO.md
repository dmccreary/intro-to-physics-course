# Zensical Migration TODO

Written during the MkDocs → Zensical migration
(`.github/workflows/docs.yml`, `overrides/main.html`, `exclude_docs`).
This file is excluded from the built site via `exclude_docs: **/TODO.md`
in `mkdocs.yml` — it's a note for the author, not a page.

## Pre-existing content gap: 4 story panels never generated

`mkdocs build --strict` fails with 9 warnings, all tracing to the same root
cause: 4 of the 11 graphic-novel stories under `docs/stories/` reference
panel images that were never generated. None of this was introduced by the
Zensical migration — confirmed via `git diff` that the only lines the
migration touched in these files were the `image:` frontmatter path and
the added `social: {cards: false}` block.

- `docs/stories/archimedes/index.md` — references `image-07.png` (the real
  file on disk is `image-07.jpg`, a wrong-extension reference) and
  `image-13.png`/`image-14.png` (the directory only has panels 01–12,
  `image-07` being the lone `.jpg` among `.png` files; panels 13–14 were
  never generated).
- `docs/stories/galileo/index.md` — `image-13.png`/`image-14.png` missing.
- `docs/stories/lise-meitner/index.md` — `image-13.png`/`image-14.png` missing.
- `docs/stories/vera-rubin/index.md` — `image-13.png`/`image-14.png` missing.

`zensical build -s` does **not** flag any of this (it doesn't check
inline markdown image links the way MkDocs' strict mode does), so the
live Zensical-built site is unaffected in terms of build success — the
pages just render with a few broken `<img>` tags where those panels would
go. Not fabricated or fixed here; needs either the missing panel images
generated, or the dead references removed from the story text.
