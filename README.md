# Everything Handbook

My blog posts and guides, all in plain Markdown. The blog is shown on [thanapon.me](https://thanapon.me).

| Folder | What is inside |
|--------|----------------|
| [blog/](blog/) | Posts and reflections |
| [guides/](guides/) | How to do something, step by step |
| [templates/](templates/) | Starting points for each kind |
| [assets/uploads/](assets/uploads/) | Images |

## Write something new

1. Copy a file from `templates/` into `blog/` or `guides/`.
2. Name the file after its slug, for example `guides/my-first-guide.md`.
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

`Draft` keeps a page off the website, but anyone can still read the file here. Private writing does not belong in this repository.
