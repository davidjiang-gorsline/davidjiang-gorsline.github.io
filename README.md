# davidjiang-gorsline.github.io

Source for my personal website: <https://davidjiang-gorsline.github.io>

## Where things live

| To change | Edit |
| --- | --- |
| All the text on the site | `index.md` |
| Site title and description | `_config.yml` |
| Menu, banner text and contact links | `_layouts/default.html` |
| Styling | `assets/css/style.css` |
| Banner drawing | `assets/media/images/forecast.svg` |
| Photo | `assets/media/images/avatar.jpg` |

## Add a note

Create `_posts/YYYY-MM-DD-title.md`. A Notes section then appears on the home page, and the note is added to the RSS feed:

```markdown
---
title: My note
---

Text of the note.
```

## Preview locally

Requires Ruby and Bundler.

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>. Changes pushed to `master` are published by GitHub Pages.
