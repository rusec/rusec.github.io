# RUSEC Website

Source for [www.rusec.club](https://www.rusec.club/), the website of the Rutgers Security Club (RUSEC). It is a static site built with [Hugo](https://gohugo.io/) on top of [`rusec/osprey-delight`](https://github.com/rusec/osprey-delight), the club's fork of the [Osprey Delight theme by kdevo](https://github.com/kdevo/osprey-delight). 

Both the theme fork and this website were developed by the 2026-2027 Webmaster with simplicity, speed, accessibility, and privacy in mind. Read this documentation and `content/blog/example-post.md` before contributing.

## Repository layout

```
assets/
  banner/              homepage banner layers
  blog/images/<post>/  post photos that Hugo converts to WebP at build time
  css/custom.css       site-specific styles
  eboard/              current eboard photos, resized to 400×400 WebP at build time
content/
  _index.md            homepage text and buttons
  about.md             About page text (eboard populated by data/eboard.yaml)
  blog/                blog posts in Markdown
data/
  eboard.yaml          data for displaying current and past executive boards
  icons.yaml           short names for Font Awesome icons in use
layouts/               templates that override or extend the theme
static/fonts/          self-hosted fonts and their licenses
.github/workflows/     the build and deploy workflow
tools/go.mod           pins the Hugo version
hugo, hugo.cmd         wrappers that run the pinned Hugo
hugo.yaml              site configuration, social links, and menu
```

## Editing content

No local development tools are needed to edit the following parts of the site, though an editor with Markdown and YAML highlighting support is recommended for editing those types of files.

### Blog posts

`content/blog/example-post.md` shows every Markdown feature and shortcode the site supports. See how each feature appears on the site at https://www.rusec.club/blog/example-post/, and compare it with the raw Markdown file to see how each feature is written. The page is published but hidden from every post list (the homepage and /blog), the RSS feed, and the sitemap. Search engines are asked not to index it.

To keep a post entirely off the site while you work on it, add `draft: true` to its front matter. If you have the necessary local development tools (see the "site structure" section below), you can preview drafts at http://localhost:1313/ with `./hugo server -D` (capital D). Drafts are still checked during every build, so breaking a shortcode in a draft also stops the live site from building.

To make your own post, add a Markdown file to `content/blog/`. Use and tidy the front matter in `example-post.md`. File names become URLs, so name posts, folders, and photos in lowercase with hyphens, like `maccdc-regional-2023.md`.

After stripping photos of EXIF data, store the photos in `assets/blog/images/<post-name>/`. Files in `assets/` get resized and converted to WebP at build time. Files in `static/` are served unchanged.

Insert each photo into the post with the `figure` shortcode:

  ```
  {{< figure src="/blog/images/<post-name>/<image-name>.jpg" caption="Team photo" width=640 height=480 >}}
  ```

  The caption is also used as the alt text for accessibility purposes. 

Use "`<First_Name> <Last_Initial>`" when naming past members. Be mindful of the fact that this site is live and its history is recorded in a public repository on GitHub.

### Page text

Each page's intro text goes under the front matter in its Markdown file: `content/_index.md` for the homepage, `content/about.md` for About, and `content/blog/_index.md` for /blog. You can leave it blank like on the blog page.

### Eboard

Edit `data/eboard.yaml`. For a photo, strip its EXIF data, put it in `assets/eboard/`, and set `photo: "eboard/<file-name>.jpg"` on that member. Hugo converts it to a 400×400 WebP. Use a square photo; anything else is cropped from the center. Current-board cards without a photo show a placeholder.

## Editing the site structure

Any changes besides the ones above require you to download the necessary development tools so you can test your changes before pushing them. These include new layouts and features as well as theme fixes from the Osprey Delight fork.

You need [Go](https://go.dev/dl/) 1.27 or newer. The repo pins Hugo 0.170.1 in `tools/go.mod` and runs it through a wrapper script. On Windows, use `hugo.cmd` in place of `./hugo`.

```sh
./hugo server        # local preview at http://localhost:1313, reloads on save
./hugo server -D     # build including draft posts
./hugo --gc          # clean up unused build artifacts
./hugo               # production build into public/
```

The first run downloads Hugo and the theme module, so it takes a while. Later runs are faster.

If the dev server stops picking up changes (such as when adding a new file under `static/`, a new icon in `data/icons.yaml`, or a change to `hugo.yaml`), stop it with `Ctrl+C` and start it again.

### How this site works

We make extensive use of Hugo's partials and shortcodes features, as well as some from the Osprey Delight theme. We override the theme's layouts to add our own functionality and style.

| File | What it does |
| --- | --- |
| `layouts/index.html` | Homepage: intro text, the two latest posts, and a link to all posts. |
| `layouts/about.html` | About page: text, current eboard, and past eboards behind a toggle. Used by `layout: about` in `content/about.md`. |
| `layouts/blog/list.html` | The /blog page, based on the theme's list template. |
| `layouts/blog/single.html` | Post pages with description, byline, optional cover image, and previous/next links. |
| `layouts/partials/body-top.html` | Banner, nav bar, light/dark toggle, and mobile menu. |
| `layouts/partials/footer.html` | Sitemap and Connect columns. |
| `layouts/partials/head.html` | Copy of the theme's `<head>` without its `<base href>` tag to override the theme's one-page layout approach. Also adds a `robots` meta tag when a page's front matter sets `robots` (for example `robots: noindex`). |
| `layouts/partials/head-extended.html` |  The light/dark mode script, font preloads, and favicons. |
| `layouts/partials/post-entry.html` | One post entry in a list. |
| `layouts/partials/eboard-members.html` | Eboard cards. |
| `layouts/shortcodes/figure.html` | Replaces Hugo's built-in `figure` so photos get resized. |
| `layouts/shortcodes/button.html` | Outlined link button. |
| `layouts/partials/lazyimg-setup.html` | Intentionally empty so the site doesn't load a lazysizes script from the theme. |
| `layouts/robots.txt` | Blocks some AI training crawlers and points search engines to the sitemap. Enabled by `enableRobotsTXT: true` in `hugo.yaml`. |
| `layouts/sitemap.xml` | Lists every page, including the homepage and /blog, which the theme's one-page sitemap leaves out. Skips pages with `sitemap: disable: true`. |

A few design notes:
- The icon system is from [hugo-mods/icons](https://github.com/hugo-mods/icons) with Font Awesome 5 Free. Short names live in `data/icons.yaml`. Templates call them with `{{ partial "icon" (dict "context" . "name" "home") }}`, passing the page as `context` (use `$` inside a `range`, `.Page` in a shortcode).
- The site starts in dark mode even if a visitor's system is set to light. The toggle switches modes and saves the choice in `localStorage`. A small script in `<head>` applies the saved choice before the page draws.
- Typography is based on Matthew Butterick's [Practical Typography](https://practicaltypography.com/) with headings sized on Robert Bringhurst's traditional scale.

### Using theme updates

The theme is imported as a Hugo Module in `hugo.yaml` and pinned in `go.mod`.

To use a theme update:

1. Make the change in [`rusec/osprey-delight`](https://github.com/rusec/osprey-delight), then tag and push a new version.
2. In this repo, run `./hugo mod get -u github.com/rusec/osprey-delight/v5`.
3. Commit the updated `go.mod` and `go.sum`.

To try theme changes before tagging, point the module at a local checkout:

```sh
HUGO_MODULE_REPLACEMENTS="github.com/rusec/osprey-delight/v5 -> ../../osprey-delight" ./hugo server
```

## Deployment

`.github/workflows/gh-pages.yml` builds the site with `./hugo --minify` on every pull request. Pushing to `hugo-migration` deploys the result to GitHub Pages (serving from www.rusec.club) if the build is successful.

## Planned changes
- Rebuild the banner as a parallax scene with SVG layers.
- As the blog grows, reenable the tags and categories features to organize blog posts (remove `disableKinds` in `hugo.yaml`).

## Licenses

- Site content © Rutgers Security Club.
- Theme: [osprey-delight](https://github.com/rusec/osprey-delight), Apache License 2.0.
- Fonts: Space Grotesk and Source Sans 3, SIL Open Font License 1.1 (see `static/fonts/OFL-*.txt`).
- Icons: Font Awesome Free (icons under CC BY 4.0).
