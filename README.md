# Maraton Selawase — Blogger Theme

Custom **classic HTML template** for the personal blog [Maraton Selawase](https://maratonselawase.blogspot.com/).

Medium-inspired, read-first layout: a clean homepage feed with excerpts, full articles on post pages, and a responsive navigation bar. Built for [Blogger](https://www.blogger.com/) classic templates (not Layout/XML themes).

## Features

- **Homepage feed** — post cards with title, author, date, 3-line excerpt, tags, and “Read more”
- **Article pages** — full-width reading layout with Source Serif 4 typography and reading progress bar
- **Navigation** — Home, Archive, About, topic labels (from JSON feed), and search
- **Mobile menu** — hamburger nav, wrapped topic pills, search icon in the header, search box at the bottom of the menu
- **Archive** — collapsible year → month accordion with post title lists (newest first)
- **About page** — in-page `#about` section using Blogger profile data
- **Labels / tags** — loaded dynamically via Blogger JSON feed (classic templates do not support `$BlogItemLabel$`)
- **HTTPS-safe links** — relative internal URLs and automatic `http://` → `https://` upgrades
- **Mobile desktop template** — scripts to avoid Blogger’s separate `?m=1` mobile theme when possible

## Repository structure

| File | Purpose |
|------|---------|
| `index.html` | Blogger theme — copy entire file into **Theme → Edit HTML** |

## Deploy to Blogger

1. Open [Blogger](https://www.blogger.com/) → your blog → **Theme**
2. Click **Edit HTML** on the custom theme
3. Select all existing code, delete it, and paste the contents of `index.html`
4. Click **Save**

That is the only file you need. Changes in this repo are **not** live until you copy/paste (or automate via the [Blogger API](https://developers.google.com/blogger/docs/3.0/getting_started)).

### Recommended Blogger settings

| Setting | Where | Value |
|---------|--------|--------|
| Navbar gadget | **Layout** → Navbar | **Off** |
| Mobile theme | **Theme** → ⋮ → **Mobile settings** | **No — show desktop template on mobile devices** |
| Labels | Post editor → Labels | Add labels (e.g. `tetes`, `daur`) for topic nav |
| Feed excerpts | Post editor | Insert **Jump break** where the homepage preview should end |
| About text | **Settings** → **Basic** / your Google profile | Fill **About me** for the About page |

### Mobile

The template is responsive. In **Theme → ⋮ → Mobile settings**, choose **No — show desktop template on mobile devices** so Blogger does not serve a separate `?m=1` mobile theme.

`index.html` also includes scripts that redirect mobile visitors to `?m=0`. If classic templates do not show a Mobile settings option, see [Nitecruzr’s guide](https://blogging.nitecruzr.net/2012/12/disable-mobile-template-on-your-blog-as.html) (upgrade → disable mobile → revert to classic).

## Local development

This project is a single HTML file. There is no build step.

```bash
# Clone the repo
git clone <your-repo-url>
cd maratonselawase.blogspot.com

# Edit the template locally (VS Code, Cursor, etc.)
# Then deploy manually via Blogger Theme → Edit HTML
```

To preview layout locally, open `index.html` in a browser. **Blogger tags** (`<$BlogTitle$>`, feeds, archives, etc.) only render on the live blog.

## How it works

### Classic Blogger tags

Uses standard classic template conditionals and tags:

- `<MainPage>`, `<ItemPage>`, `<ArchivePage>`, `<MainOrArchivePage>`
- `<Blogger>`, `<$BlogItemTitle$>`, `<$BlogItemBody$>`, `<BloggerArchives>`, etc.

### JavaScript enhancements

| Feature | Mechanism |
|---------|-----------|
| Topic nav & post tags | `/feeds/posts/default?alt=json-in-script` |
| Archive index | Feed data grouped by year/month |
| Author photo fallback | `author.gd$image` from feed when `$BlogOwnerPhotoUrl$` is empty |
| Search | `GET /search?q=…` (Blogger built-in search) |
| HTTPS | Relative paths (`/`, `/#archive`) + `upgradeInsecureLinks()` |

### Homepage sections (hash routes)

| URL | Section |
|-----|---------|
| `/` | Post feed |
| `/#archive` | Archive accordion |
| `/#about` | About Me |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Mobile shows old layout | **Theme → Mobile settings** → desktop template on mobile; re-save `index.html` |
| Search warns “not secure” | Ensure latest `index.html` is saved (form uses `/search` + HTTPS upgrade) |
| Topics empty in nav | Add **Labels** to posts in Blogger |
| Profile photo missing | Set photo in Blogger/Google profile; feed fallback loads automatically |
| Excerpt shows full post | Add a **Jump break** in each post |

## License

[MIT](LICENSE) — Copyright (c) 2026 Maraton Selawase. Use, modify, and distribute freely; keep the copyright notice. Attribution appreciated.
