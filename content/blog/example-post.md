---
title: "Example Post" # used in lists and the browser tab
heading: "Everything you can do with a post here" # overrides the page's h1
date: 2026-12-25
author: 2026–2027 Webmaster
description: "A reference post showing the Markdown features and shortcode this site supports"
image: "/blog/images/maccdc-regional-2023/badges-blog-posts.jpg" # optional
# aliases: # optional, redirects old links to this post
#   - "/blogs/<post-name>"
#   - "/blogs/<post-name>.html"
# draft: true # optional, keeps a post off the site until you remove this line
build: # THIS EXAMPLE ONLY, delete in your post: hides it from every list
  list: never
sitemap: # THIS EXAMPLE ONLY, delete in your post: leaves it out of the sitemap
  disable: true
robots: noindex # THIS EXAMPLE ONLY, delete in your post: asks search engines to skip it
---

If you found this page, congratulations! Thie page demonstrates the features of the RUSEC website to blog contributors.

This page is published but hidden: it isn't listed anywhere on the site, and search engines are asked to skip it. Open `content/blog/example-post.md` in the site repository to see how each feature below is written.

## Text

Plain text, ***bold italic***, ~~strikethrough~~, and `inline code`. You should probably stick to just **bold** or just *italic*, never both.

Goldmark's typographer in Hugo turns "straight quotes" and 'single quotes' into curly ones, `--` into an en dash (9--5), `---` into an em dash---like this---and `...` into an ellipsis...

A backslash `\` at the end of a line\
forces a line break. Escape Markdown characters with backslash: \*not italic\*.

Emoji are typed directly: 🔒 💻 🚩

## Links

A bare URL that links itself: https://discord.rusec.club.

[An inline link](https://github.com/rusec) shows text in place of the URL.

## Headings

For stylistic reasons, stick to second level (above) and third level (below) headings within a post body.

### Heading with a custom ID {#custom-id}

[This link jumps to the custom ID](#custom-id). Every heading gets an ID from its text automatically.

## Lists

- Unordered item
- Another item
  - Nested item
  - Another nested item
- Last item

1. Ordered item
2. Another item
   1. Nested ordered item
3. Last item

A list can start at any number:

5. Fifth item
6. Sixth item

Task lists:

- [x] Task list item, done
- [ ] Task list item, not done

## Quotes

> A blockquote. Use it for things people said.
> It can span several paragraphs.
> > And it can be nested.

## Code

A fenced block with a language gets syntax highlighting:

```python
def flag(secret: str) -> str:
    return f"RUSEC{{{secret}}}"
```

```bash
nmap -sV -p- 10.0.0.0/24
```

The `highlight` shortcode adds line numbers and highlighted lines:

{{< highlight go "linenos=table,hl_lines=2" >}}
package main
import "fmt"
func main() { fmt.Println("hello") }
{{< /highlight >}}

## Tables

| Left aligned | Centered | Right aligned |
| :----------- | :------: | ------------: |
| Day 1        | Servers  |            10 |
| Day 2        | Cloud    |            20 |

## Footnotes

A sentence with a footnote.[^1] 

Footnotes are numbered automatically and listed at the end of the post.[^note]

[^1]: The first footnote.
[^note]: Footnote labels can be words; they still show as numbers.

## Images

The `figure` shortcode resizes images in `assets/` to WebP and lazy-loads them. `caption` doubles as alt text; `alt` overrides it, and `width`/`height` set the display size.

{{< figure src="/blog/images/maccdc-regional-2023/badges-blog-posts.jpg" caption="A caption with *Markdown* in it" alt="MACCDC 2023 badges for each team, fanned out in two hands" width=480 height=640 >}}

## Buttons

The `button` shortcode makes a red outline button. An `icon` from `data/icons.yaml` is optional, and external links open in a new tab.

{{< button href="/blog/" >}}All posts{{< /button >}} {{< button href="https://discord.rusec.club" icon="discord" >}}Join our Discord server{{< /button >}}

## Abbreviations

The `abbr` shortcode shows the full term on hover: {{< abbr "Mid-Atlantic Collegiate Cyber Defense Competition" >}}MACCDC{{< /abbr >}}. Without inner text it uses the initials: {{< abbr "Capture The Flag" />}}.

## Collapsible sections

{{< details summary="Click to expand" >}}
Hidden until opened. **Markdown** works in here too.
{{< /details >}}

## Videos

The `youtube` shortcode embeds a video by its ID (the part after `/shorts/` or `watch?v=` in its URL).

{{< youtube id="k3Q1d6ezQbQ" loading="lazy" >}}

## Automatically generated QR codes

{{< qr text="example.net" class="qr" alt="Example QR code to example.net" />}}