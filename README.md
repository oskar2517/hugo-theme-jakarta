# Jakarta

A classic Hugo theme with a fixed left sidebar and a tab-style navigation bar. Requires Hugo 0.146.0 or newer.

## Preview

A live preview of an example site can be found [here](https://oskar2517.github.io/hugo-theme-jakarta/).

<a href="gh_assets/screenshot.png"><img height="500px" src="gh_assets/screenshot.png"></a>

## Installation

```sh
git clone https://github.com/oskar2517/hugo-theme-jakarta themes/hugo-theme-jakarta
```

```toml
# hugo.toml
theme = 'hugo-theme-jakarta'
```

To preview the example site from this repository (the repository folder must be named `hugo-theme-jakarta`):

```sh
cd exampleSite
hugo server
```

## Configuration

See [`exampleSite/hugo.toml`](exampleSite/hugo.toml) for a complete configuration.

| Setting              | Purpose                                                            |
| -------------------- | ------------------------------------------------------------------ |
| `title`              | Site title, used in the page title and as the logo's alt text      |
| `copyright`          | Footer text, next to a link to the RSS feed                        |
| `params.description` | Default description for search engines and shared links            |
| `params.logo`        | Logo path, relative to `static/`. Defaults to `img/logo-small.png` |
| `params.banner`      | Text below the logo                                                |
| `params.sidebar`     | Link groups in the left sidebar                                    |
| `menus.main`         | Optional, replaces the generated navigation bar                    |
| `params.images`      | Optional, default preview image for shared links                   |

The banner, sidebar groups and copyright are left out when they are not configured. The RSS link is left out when the
site has no RSS feed, for example with `disableKinds = ['rss']`.

### Navigation

The navigation bar is generated from the top level of `content/`: Home first, then every page and section. Front matter
controls each entry:

```yaml
---
title: Get in Touch
linkTitle: Contact # optional, shorter name for the navigation bar
weight: 30         # optional, lower weights come first
---
```

To keep a top-level page out of the navigation bar, for example a company address linked from the sidebar:

```yaml
---
title: Address
params:
  navbar: false
---
```

To define the navigation bar by hand instead, configure `menus.main`. It then replaces the generated one entirely:

```toml
[[menus.main]]
  name = 'Features'
  pageRef = '/features'
  weight = 10
```

Pages inside a section, such as `documentation/getting-started.md`, start with a bullet list of breadcrumbs leading from
the top-level section to the current page.

To use a folder only as a heading, without a page of its own, add this to its `_index.md`. It is then shown as plain text
in lists and breadcrumbs, and the pages inside it work as usual:

```yaml
---
title: Further Reading
build:
  render: never
---
```

### Sidebar links

The sidebar is independent of the navigation. Add as many groups as you like:

```toml
[[params.sidebar]]
  title = 'Legal'
  links = [
    { name = 'Address', url = '/address/' },
    { name = 'License', url = 'https://example.org/license' },
  ]
```

### Meta tags

Every page gets a description, a canonical URL, and Open Graph and Twitter tags for link previews. Both of these are
optional:

```yaml
---
title: Features
description: What Jakarta can do. # otherwise the start of the content
images: [preview.jpg]             # otherwise params.images, then the logo
---
```

Images can be page resources, paths relative to `static/`, or full URLs. Set `baseURL` to the site's real address, since
these tags need absolute URLs.

### Blog

The section `content/blog/` lists its posts with title, date, preview image and description. Posts are sorted newest first.

```yaml
---
title: Hello World
date: 2026-12-19
description: My first post. # optional, otherwise the beginning of the post
images: [preview.jpg]       # optional, the first one is the preview image
---
```

To use this list for a section with another name, add `type: blog` to its `_index.md`.

## Content

Regular Markdown is styled out of the box. Buttons, blocks, captioned tables, full-width tables and `<q>` quotes are
written as HTML, which Hugo only renders with this setting:

```toml
[markup.goldmark.renderer]
  unsafe = true
```

```html
<a class="button" href="#">Download now</a>

<div class="block">

Markdown works in here, as long as it is surrounded by blank lines.

</div>
```

[`exampleSite/content/_index.md`](exampleSite/content/_index.md) shows every element.
