# 📚 CloudCannon Platform Documentation

Welcome! This is the source repository for the **CloudCannon platform documentation** — the official docs site at [cloudcannon.com/documentation](https://cloudcannon.com/documentation/). It covers everything users and developers need to know about CloudCannon, from getting started to advanced configuration.

Built with [Lume](https://lume.land/) (a Deno-based static site generator), MDX content, and JSX/TSX components.

---

## 🗺️ Finding your way around

The documentation is organized into clear sections so you can find what you need quickly:

* **User Articles** (`user/articles/`) — Explanations of CloudCannon concepts and features for all users.
* **User Guides** (`user/guides/`) — Step-by-step instructions for common tasks.
* **User Glossary** (`user/glossary/`) — Definitions of key terms used across the platform.
* **Developer Articles** (`developer/articles/`) — In-depth explanations for developers integrating with CloudCannon.
* **Developer Guides** (`developer/guides/`) — Hands-on walkthroughs for developer workflows.
* **Developer Reference** (`developer/reference/`) — Technical reference material, split into Site configuration (config files you add to your repo) and Platform (the CLI, SDK, API, and Permissions).
* **Changelog** (`changelogs/`) — Release notes organized by year.

Content follows a modified [Diátaxis framework](https://diataxis.fr/) — separating explanations, instructions, guides, and reference material so readers always land in the right place.

---

## 🚀 Getting started

1. [Install Deno](https://docs.deno.com/runtime/getting_started/installation/) via curl, brew, or your preferred method.
2. Run `deno task serve:fast` to build the site and start a local dev server.

Deno doesn't have a separate dependency-install step; the first run will download and cache everything automatically.

**Available tasks:**

| Task | Command | Description |
|------|---------|-------------|
| `serve:fast` | `deno task serve:fast` | **Start here.** Build without the generated reference pages + start dev server |
| `serve:fast:local-docshots` | `deno task serve:fast:local-docshots` | Same as `serve:fast`, plus local docshots * |
| `serve:only` | `ONLY=developer/articles/what-is-dns.mdx deno task serve:only` | Same as `serve:fast`, but builds only the pages you list |
| `serve` | `deno task serve` | Build including the reference pages + start dev server. Slow, and can run out of memory |
| `serve:local-docshots` | `deno task serve:local-docshots` | Same as `serve`, plus local docshots * |
| `build` | `deno task build` | Build the static site with Pagefind. Used by CI |
| `check-links` | `deno task check-links` | Check for broken internal links |
| `check-images` | `deno task check-images` | Check for broken images (local, DocShot, and external) |

\* These tasks create a symlink to `../app/app/assets/e2e/screenshots`, so DocShots resolve against your local screenshots instead of the published ones. This only works if you have the [app](https://github.com/CloudCannon/app) repo cloned as a sibling directory. The app repo is a private repository only available to CloudCannon employees.

### Why use the fast version?

The `:fast` tasks set `SKIP_REFERENCE=1`, which skips generating the automated reference pages under `/developer-reference/`. Building them is the slowest part of the build and the usual cause of out-of-memory failures.

### What every serve task skips

Separately from `SKIP_REFERENCE`, **any** serve task only builds changelogs from the last 6 months. This is gated on dev mode rather than on `:fast`, so `serve` and `serve:fast` behave the same way here. Older entries are still in the repo, they're just not rendered, and links to them will 404 locally.

Override the window with `CHANGELOG_MONTHS`:

```sh
CHANGELOG_MONTHS=24 deno task serve:fast
```

Production builds are unaffected — `deno task build` renders every changelog back to 2015.

Any serve task also skips the plugins that reprocess the whole site on every save: Pagefind, the sitemap, the markdown copies, `llms.txt` and the feeds. That keeps rebuilds after an edit quick. Prefix with `LOCAL_SEARCH=1` to keep them, for example when you're working on search.

### Build only some pages

`serve:only` builds only the Markdown pages you set with `ONLY`. Give it a file, a folder, or several of either separated by commas. A single file builds in a couple of minutes, and edits to it show up within seconds:

```sh
ONLY=developer/articles/what-is-dns.mdx deno task serve:only
ONLY=developer/articles/what-is-dns.mdx,developer/articles/configure-external-dns.mdx deno task serve:only
ONLY=developer/articles deno task serve:only
```

Links to pages you didn't list will 404 locally. `ONLY` also works with the other serve tasks, such as `ONLY=developer/articles/what-is-dns.mdx deno task serve:fast:local-docshots`.

## 🔍 Development with Search

The site uses [Pagefind](https://pagefind.app/) for search functionality. Pagefind
is integrated into Lume via `_config.ts` and runs automatically after each build.

Serve tasks skip Pagefind by default. Run `LOCAL_SEARCH=1 deno task serve:fast` and search will work. Note that a fast build won't index the generated reference pages, so they won't appear in local search results.

## 📁 Directory layout

### Content

- `developer/` — Developer-facing documentation (`articles/`, `guides/`, `reference/`).
- `user/` — User-facing documentation (`articles/`, `guides/`, `glossary/`).
- `changelogs/` — Release notes organized by year.
- `beta/` — Documentation for features currently in beta.
- `uploads/` — Directory for CMS-uploaded files.
### Site infrastructure

- `_components/` — Lume JSX/TSX components, available under the `comp` namespace in content and layout files.
- `_includes/` — Layouts, plus `scripts/` (bundled with esbuild) and `styles/` (bundled with Sass).
- `_data/` — Global data files (YAML/JSON). Available on the global scope — e.g. `site.navigation`, not `site.data.navigation`.
- `_config.ts` — Main Lume configuration; imports and configures all plugins.
- `_config/` — Additional Lume configuration modules (e.g. Prism, `llms-text`).
- `_plugins/` — Custom Lume plugins (e.g. Pagefind wrapper).
- `_scripts/` — Utility scripts (e.g. `check-links.ts`).
- `_reference/` — Reference source material.
- `assets/` — Static assets. SCSS and JS files are processed by their respective bundlers; other files pass through as-is.
- `cloudcannon.config.yml` — CloudCannon CMS configuration (collections, inputs, editor settings).

## ⚙️ Lume Config

Lume is configured in `_config.ts`. This is where all plugins are imported and defined.

## 🧩 Using a component

Components are available under the `comp` namespace wherever you are.

In an `mdx` file:

```md
<comp.Notice info_type="info">

    Alternatively, drag and drop files into the File Browser.

</comp.Notice>
```

In a `tsx` file:

```tsx
export default function ({ comp }) {
  return (
    <comp.Notice info_type="info">
      Alternatively, drag and drop files into the File Browser.
    </comp.Notice>
  );
}
```

## ✏️ Writing JSX/TSX components

A good sample is `_components/DocsImage.tsx`:

```md
Usage: <comp.DocsImage path="/img.png" alt="Alt text" type="screenshot" />
```

```tsx
import type { Helpers, Comp } from "../_types.d.ts";

interface DocsImageProps {
  type?: string;
  path: string;
  alt?: string;
  title?: string;
  comp: Comp;
}

export default function DocsImage(
  { type, path, alt, title, comp }: DocsImageProps,
  helpers: Helpers,
) {
  return (
    <comp.ImageWrapper src={helpers.url(path)} alt={alt} title={title} type={type} />
  );
}
```

The first argument is an object containing any props passed to the component. If
the component wraps markdown, that content will be available as `children`.

The second argument contains site helpers — e.g. the filters available in
templates. Where a layout might do `{{ title | md }}`, your component can do
`{ helpers.md(title) }`.

## 🔧 Tweaking the output HTML

Lume allows us to write rich postprocessing using a DOM as part of the SSG, for
example to add hash links to all of our headings we can write:

```js
site.process([".html"], (page) => {
    page.document.querySelectorAll('h1').forEach((el) => {
        el.addAttribute("id", slugify(el.innerText));
    }
});
```

## 🖼️ Inlining images

The `inline` attribute can be added to an `img` tag, and the build process will
convert that to an inline image rather than a URL. If the path leads to an SVG,
the `img` tag will be turned into an `svg` one.
This lets us keep our SVG icons in a sane location within assets, but inline
them as needed without the indirection of an include. e.g.:

```html
<img src="/assets/img/arrow.svg" class="my-class-name" inline>
```

becomes:

```html
<svg
  class="my-class-name"
  width="8"
  height="12"
  viewBox="0 0 8 12"
  fill="none"
  xmlns="http://www.w3.org/2000/svg"
>
  <path
    d="M0.589844 1.41L5.16984 6L0.589844 10.59L1.99984 12L7.99984 6L1.99984 0L0.589844 1.41Z"
    fill="#393939"
  />
</svg>
```

## 📦 Bundling packages

The esbuild flow on this website utilizes Deno rather than Node for module
resolution. Add npm packages to the `imports` block in `deno.json`, pinned with
`npm:name@version`, then import them by their bare name. See
`_includes/scripts/alpine.js`:

```js
import Alpine from "alpinejs";
import intersect from "@alpinejs/intersect";
```

Run `deno install` after adding one so it lands in `node_modules` and
`deno.lock`. These don't need to be added to a `package.json` anywhere. (This
repo should never have a `package.json` in it).

---

## ✅ CI and quality checks

A [GitHub Actions workflow](.github/workflows/linting.yml) runs on every push and PR to `main`:

1. **Lint** — `deno lint` and `deno check --all` (TypeScript type-checking).
2. **Check Links** — builds the full site, then runs `deno task check-links` to catch broken internal links.
3. **Check Images** — runs `deno task check-images` against the built site to catch broken images (local files, DocShots, and other external URLs).

Run these locally before opening a PR to catch issues early:

```sh
deno lint
deno check --all
deno task build && deno task check-links && deno task check-images
```

---

## 🤝 Contributions and Style Guide

We welcome open-source contributions! To submit a fix or improvement:

1. Fork the repository at [github.com/CloudCannon/platform-documentation](https://github.com/CloudCannon/platform-documentation).
2. Create a branch for your change.
3. Follow the Style Guide (`STYLE_GUIDE.mdx`) for content conventions.
4. Open a Pull Request — we'll review it and get back to you.

Before contributing content, please read the **Style Guide** located at `STYLE_GUIDE.mdx` in the repository root. It covers:

* Writing standards and voice/tone
* The Diátaxis content framework
* Formatting conventions
* Component usage
* Link and accessibility guidelines

---

## 🔗 Resources and Contact

| Resource | Link |
|----------|------|
| 🌐 Live documentation | [cloudcannon.com/documentation](https://cloudcannon.com/documentation/) |
| 💬 Community forum | [community.cloudcannon.com](https://community.cloudcannon.com/) |
| 📝 Documentation feedback | [Documentation Feedback forum](https://community.cloudcannon.com/c/documentation-feedback/) |
| 🆘 Support | [cloudcannon.com/support](https://cloudcannon.com/support/) |
| 🐙 GitHub repository | [CloudCannon/platform-documentation](https://github.com/CloudCannon/platform-documentation) |
| ✉️ Technical Writer | [ella@cloudcannon.com](mailto:ella@cloudcannon.com) |

Have questions, suggestions, or just want to say hi? We'd love to hear from you! 💙☁️
