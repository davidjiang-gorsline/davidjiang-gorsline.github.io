# davidjiang-gorsline.github.io

Source for my personal website: <https://davidjiang-gorsline.github.io>

## Where things live

| To change | Edit |
| --- | --- |
| Home, Research, Projects, Publications, Contact | the matching `.md` file in the repository root (`index.md` is Home) |
| Navigation, colours, social links | `_config.yml` |
| Photo | `assets/media/images/avatar.jpg` |

## Add a note

Create `_posts/YYYY-MM-DD-title.md`. It then appears on the Notes page and in the RSS feed:

```markdown
---
title: My note
tags: [evaluation]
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

## Credits

Built with [Beautiful Jekyll](https://beautifuljekyll.com) by Dean Attali, under the MIT License (see `LICENSE`).
