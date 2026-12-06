# agirakarfatih.github.io

Personal website of Fatih Ağırakar. Plain HTML, no build step.

## Editing content

Everything you'd normally change lives in `content/`:

| File | What it is |
|---|---|
| `content/posts.json` | Writing (science and personal posts) |
| `content/places.json` | Places on the map (`been` or `next`) |
| `content/picks.json` | Listening: the newest date is shown as this week's pick |
| `content/now.json` | The /now page |

The easiest way to edit them is **Pages CMS**: go to https://app.pagescms.org, sign in with GitHub, open this repository, and use the forms (configured in `.pages.yml`). Each save is a commit, and the site updates a minute or two later.

You can also edit the JSON files directly on GitHub (pencil icon).

## Other files

- `index.html`: the whole site (pages, drawings, the Fly south game)
- `world.json`: coastlines for the map, simplified from [Natural Earth](https://www.naturalearthdata.com/) (public domain)
- `images/`: pictures uploaded through Pages CMS
- `cv_fatih.pdf`: CV
