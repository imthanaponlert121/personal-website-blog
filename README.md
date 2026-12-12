# Personal Website: Blog

The blog posts for [thanapon.me](https://thanapon.me), written in plain Markdown.

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE)

I am a Chemical Engineering student moving into cloud infrastructure and cybersecurity. Posts here are copied to my website once a day. Guides, notes and code live in [Everything Handbook](https://github.com/imthanaponlert121/Everything-Handbook).

| Folder | What is inside |
|--------|----------------|
| [blog/](blog/) | Posts and reflections |
| [templates/](templates/) | Starting point for a post |
| [assets/uploads/](assets/uploads/) | Images |

## Write something new

You need Git, or a browser with [Pages CMS](https://pagescms.org).

1. Copy `templates/blog.md` into `blog/`.
2. Name the file after its slug, for example `blog/my-first-post.md`.
3. Fill in the fields at the top, then write.
4. Change `status` when it is ready, then commit and push.

## Fields

| Field | What it means |
|-------|---------------|
| `title` | Required |
| `slug` | Required. Lowercase words joined by hyphens. It becomes the web address, so keep it the same after sharing |
| `date` | `YYYY-MM-DD`, or empty |
| `category`, `description`, `tags` | Shown on the card |
| `image` | Empty, or a path such as `/assets/uploads/photo.webp` |
| `status` | `Draft`, `Personal note`, `Published` or `removed` |
| `visual` | Card picture: `server`, `network`, `code` or `dashboard` |

`Draft` keeps a post off the website, but anyone can still read the file here. Private writing does not belong in this repository.

## Taking a post down

Set `status: removed`. Deleting the file is not enough, because the website keeps its copy so shared links keep working.

## Contributing and license

Found a mistake? See [CONTRIBUTING.md](CONTRIBUTING.md).

The writing is © 2026 Thanapon Lertsintanakorn and licensed under [CC BY 4.0](LICENSE). You may reuse it if you give credit and say what you changed.
