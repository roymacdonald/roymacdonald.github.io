# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Roy Macdonald's portfolio: a Jekyll site on GitHub Pages, published from `master`. There are no tests or linters.

## Commands

```
bundle install
bundle exec jekyll serve   # local preview
bundle exec jekyll build   # output in _site/ (gitignored)
```

The macOS system Ruby (2.6) cannot run this: `Gemfile.lock` needs Bundler 2.7.1 and a Ruby that supports ActiveSupport 8 (3.2+).

## How pages get their content

Every portfolio entry is a file in `_posts/`. Pages do not list posts by hand; they pick them in one of two ways.

**By category.** `index.html`, `work.md`, `projects.md`, `code.md` and `random.md` use `_layouts/selector.html`, which shows posts whose category equals the page's `selection` (`home` shows every category except `blog`). A post appears only if:
- `lang` is `en`. A post without `lang` is skipped. Spanish versions are separate `*_es.md` posts with `lang: es`, so they are built but never listed.
- `show_in_home` is not `false`. Despite the name, this hides the post from every selector page, not only home.

**By post id, from a CSV in `_data/`.** These are curated portfolios, not linked from the menu:
- `/dma/` and `/mda/`: `portafolio` layout, `portafolio.csv`
- `/fathom/`: `multipost` layout, `fathom.csv` (can override a post's video and link)
- `/future_sketches/`: `portafoliofs.csv`

The `id` must match Jekyll's `post.id` exactly: `/<category>/<YYYY>/<MM>/<DD>/<filename slug>`, with spaces kept and the date taken from the post's front matter, not its filename. An id that does not match is dropped without an error, so changing a post's date, category or filename can remove it from these pages.

## Post front matter

Copy a recent post such as `_posts/2024-06-10-NeutrinosAR.md`. Fields the layouts use:
- `thumb`: image for the listing grid, in `/thumbs/`.
- `video_vimeo` (the Vimeo id) with `video_width` and `video_height`, `poster_img`, or `video_gdrive`: header media.
- `galery_data` and `galery_name` (spelled this way): image gallery. `galery_data` is the name of a `_data/` CSV, without extension, with `img,thumb` columns.
- `full_title`: heading on the post page when it differs from the short `title` used in listings.
- `WIP`, `FAIL`, `macrobio`: booleans that add a notice to the post.

`js/site.js` wraps every image in a post's content in a lightbox link, so do not add one by hand.

`portafolio.html` and `multipost.html` have their own `<head>` and do not use `_includes/head.html`. A change to shared styles or scripts must be made in all three.
