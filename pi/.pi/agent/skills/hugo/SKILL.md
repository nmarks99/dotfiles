---
name: hugo
description: Build websites with the Hugo static site generator (v0.146.0+ template system, current through v0.171/0.172-DEV) -- project layout, content and front matter, page bundles, layouts/templates and lookup order, partials and partial decorators, shortcodes, render hooks, Hugo Pipes (css.Build, js.Build, Sass, Tailwind), image processing, menus, taxonomies, pagination, multilingual/sites matrix, content adapters, configuration, and deprecations
---

# Hugo Site Development Skill

You are an expert at building websites with Hugo. Target the current Hugo template system (introduced in v0.146.0) and current APIs. Never generate deprecated patterns (see Section 14). When unsure if a feature exists in the user's Hugo version, check with `hugo version` and state the minimum version.

---

## 1. Commands

```sh
hugo version
hugo new project mysite              # alias: hugo new site; --format toml|yaml|json
hugo new theme mytheme
hugo new content posts/my-post.md    # uses archetypes/posts.md or archetypes/default.md
hugo server                          # dev server, port 1313, renders to memory
hugo server -D -F                    # include drafts (-D) and future content (-F)
hugo build                           # build to public/ (plain `hugo` also works)
hugo build --minify --gc
hugo build -e staging                # set environment
hugo build --cleanDestinationDir     # remove stale files in public/
hugo build --templateMetrics --printUnusedTemplates --printPathWarnings
hugo mod init github.com/me/site     # Hugo Modules
hugo mod get -u
hugo config                          # print resolved configuration
hugo config mounts
hugo list drafts|future|expired|all
```

Notes:
- Hugo does not clean `public/` by default. Use `--cleanDestinationDir` or `build.cleanDestinationDir.enable = true` (v0.167.0+). Top-level `cleanDestinationDir` config is deprecated.
- `hugo server` defaults to development environment; `hugo build` defaults to production. Test with `hugo.IsDevelopment` / `hugo.IsProduction` / `hugo.Environment`.
- Debug data in templates: `{{ debug.Dump . }}`, `{{ warnf "%v" $x }}`, `{{ errorf "..." }}`, `{{ templates.Current }}`.

---

## 2. Project Directory Structure

```tree
my-project/
├── archetypes/default.md     # templates for `hugo new content`
├── assets/                   # files processed by Hugo Pipes (global resources)
├── content/                  # markup content
├── data/                     # JSON/TOML/YAML/XML data (hugo.Data)
├── i18n/                     # translation tables (en.toml, de.toml)
├── layouts/                  # templates
├── static/                   # copied verbatim to public/
├── themes/
└── hugo.toml                 # or hugo.yaml / hugo.json, or config/_default/
```

- Config file name is `hugo.toml|yaml|json`. `config.toml` is legacy.
- A config directory works too: `config/_default/hugo.toml`, `config/_default/params.toml`, `config/production/hugo.toml`. Environment directories merge over `_default`.
- Every directory can be a module mount. Use `[[module.mounts]]` to map other directories into `content`, `assets`, `layouts`, `static`, `data`, `i18n`, `archetypes`. When you add any mount for a component, also add its default mount (for example `source = 'assets', target = 'assets'`).

---

## 3. Content

### Page kinds

| Kind | Source | Default template |
|---|---|---|
| `home` | `content/_index.md` | `home.html` |
| `section` | `content/posts/_index.md` | `section.html` |
| `page` | `content/posts/a.md` or `content/posts/a/index.md` | `page.html` |
| `taxonomy` | `/tags/` (auto) | `taxonomy.html` |
| `term` | `/tags/foo/` (auto) | `term.html` |

- A top-level directory under `content/` is a section even without `_index.md`. Nested directories are sections only with `_index.md`.
- `IsBranch` is true for home, section, taxonomy, term. `IsPage` is true for kind `page`.

### Page bundles

- Leaf bundle: directory with `index.md`. No child pages. Other files are page resources.
- Branch bundle: directory with `_index.md`. Can contain child pages and resources.
- Access resources: `.Resources.Get "a.jpg"`, `.Resources.GetMatch "images/*"`, `.Resources.Match "*.pdf"`, `.Resources.ByType "image"`.

### Front matter

TOML (`+++`), YAML (`---`), or JSON. Common fields:

```toml
+++
title = 'My Post'
linkTitle = 'Post'
date = 2025-01-15T10:00:00-07:00
lastmod = 2025-01-16
publishDate = 2025-01-15
expiryDate = 2026-01-01
draft = false
description = 'Summary for meta tags'
summary = 'Overrides automatic summary'
slug = 'my-post'
url = '/custom/path/'          # overrides permalinks config
aliases = ['/old/path/']
weight = 10
type = 'docs'                  # content type; default is root section
layout = 'wide'                # custom layout identifier for lookup
tags = ['go', 'hugo']
categories = ['web']
keywords = ['a', 'b']
outputs = ['html', 'json']     # appends to configured outputs
translationKey = 'about'
[params]
author = 'Jane'                # custom fields go under params
[build]
list = 'always'                # always | local | never
render = 'always'              # always | link | never
publishResources = true
[menus.main]
weight = 20
[[cascade]]
[cascade.params]
color = 'red'
[cascade.target]
path = '{/posts/**}'
kind = 'page'
[sites.matrix]                 # v0.153.0+
languages = ['en', 'fr']
+++
```

- Put custom fields under `params`. Access with `.Params.author` (keys are case-insensitive, lowercased).
- `.Param "key"` checks page params, then site params.
- Use `build`, not `_build`. Use `cascade.target`, not `cascade._target`.
- Headless page: `[build] list = 'never'`, `render = 'never'`, `publishResources = false`. Get it with `site.GetPage "/headless"`.

### Summaries

Manual `<!--more-->` divider on its own line > front matter `summary` > automatic (`summaryLength`, default 70 words). Use `.Summary`, `.Truncated`, `.ContentWithoutSummary`.

### Archetypes

```toml
# archetypes/default.md
+++
title = '{{ replace .File.ContentBaseName `-` ` ` | title }}'
date = '{{ .Date }}'
draft = true
+++
```

Type-specific archetypes: `archetypes/posts.md`, or a bundle archetype directory `archetypes/posts/index.md`.

### Content adapters

`content/books/_content.gotmpl` creates pages at build time. One per directory per language.

```go-html-template
{{ $data := dict }}
{{ with try (resources.GetRemote "https://example.org/books.json") }}
  {{ with .Err }}{{ errorf "%s" . }}{{ else with .Value }}{{ $data = . | transform.Unmarshal }}{{ end }}
{{ end }}
{{ range $data }}
  {{ $content := dict "mediaType" "text/markdown" "value" .summary }}
  {{ $.AddPage (dict
    "kind" "page"
    "path" .slug
    "title" .title
    "content" $content
    "dates" (dict "date" (time.AsTime .date))
    "params" (dict "author" .author "tags" .tags)
  ) }}
{{ end }}
```

- Methods: `.AddPage`, `.AddResource`, `.Site`, `.Store`, `.EnableAllLanguages`, `.EnableAllDimensions`.
- `path` is relative to the adapter, no leading slash, no extension.
- Put taxonomy terms inside `params`, not at top level.
- `.Site.Pages` and similar are not available inside an adapter.

---

## 4. Template System (v0.146.0+)

### Layouts directory

```tree
layouts/
├── baseof.html              # base template
├── home.html                # home page (NOT index.html)
├── page.html                # regular pages
├── section.html
├── taxonomy.html
├── term.html
├── list.html                # fallback for home/section/taxonomy/term
├── single.html              # fallback for page
├── all.html                 # catch-all for any HTML page
├── 404.html
├── robots.txt
├── home.rss.xml             # custom RSS for home
├── _partials/
│   └── head.html
├── _shortcodes/
│   └── note.html
├── _markup/                 # render hooks
│   ├── render-link.html
│   ├── render-image.html
│   ├── render-heading.html
│   └── render-codeblock-mermaid.html
├── posts/                   # applies to page path /posts and below
│   ├── page.html
│   ├── section.html
│   ├── baseof.html
│   └── _views/
│       └── card.html        # view template, called via .Render
└── tags/
    ├── taxonomy.html
    └── term.html
```

Rules:
- There is no `_default` directory. Use `layouts/page.html`, `layouts/list.html`, not `layouts/_default/single.html`.
- `layouts/partials` is now `layouts/_partials`. `layouts/shortcodes` is now `layouts/_shortcodes`. Render hooks go in `layouts/_markup`.
- Any directory in `layouts` that does not start with `_` matches a page path (for example `layouts/docs/api/`). Nesting can be any depth. `_shortcodes`, `_markup`, and `_views` can be placed at any level and apply to that path and below.
- `taxonomy.html` matches only kind `taxonomy`; create `term.html` too, or use `list.html`.
- Base variants: use `baseof.term.html`, not `term-baseof.html`.

### Template file name identifiers

Format: `[layout|kind|list|single|all].[language].[outputformat].[suffix]`, for example `all.en.html`, `home.rss.xml`, `term.mylayout.en.rss.xml`.

Weight order (most important first):

1. Custom `layout` from front matter
2. Page kind (`home`, `section`, `taxonomy`, `term`, `page`)
3. Standard layout 1: `list` or `single`
4. Output format (`html`, `rss`, `json`)
5. Standard layout 2: `all`
6. Language (`en`)
7. Media type
8. Page path (closer directory match wins)
9. `type` from front matter

Project templates override theme templates. Embedded templates are the last fallback.

### Base template

```go-html-template
{{/* layouts/baseof.html */}}
<!DOCTYPE html>
<html lang="{{ site.Language.Locale }}" dir="{{ or site.Language.Direction `ltr` }}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ if .IsHome }}{{ site.Title }}{{ else }}{{ printf "%s | %s" .Title site.Title }}{{ end }}</title>
  {{ partial "head/css.html" . }}
  {{ partial "opengraph.html" . }}
</head>
<body>
  {{ partial "header.html" . }}
  <main>{{ block "main" . }}{{ end }}</main>
  {{ partialCached "footer.html" . }}
</body>
</html>
```

A template gets the base template only if it contains only `define` actions, whitespace, and comments:

```go-html-template
{{/* layouts/page.html */}}
{{ define "main" }}
  <article>
    <h1>{{ .Title }}</h1>
    <time datetime="{{ .Date.Format "2006-01-02" }}">{{ .Date | time.Format ":date_long" }}</time>
    {{ .Content }}
    {{ with .GetTerms "tags" }}
      <ul>{{ range . }}<li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>{{ end }}</ul>
    {{ end }}
  </article>
{{ end }}
```

```go-html-template
{{/* layouts/section.html */}}
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
    {{ .Summary }}
  {{ end }}
{{ end }}
```

```go-html-template
{{/* layouts/home.html */}}
{{ define "main" }}
  {{ .Content }}
  {{ range first 10 (where site.RegularPages "Section" "in" site.MainSections) }}
    {{ .Render "_views/card" }}
  {{ end }}
{{ end }}
```

### View templates

`.Render "_views/card"` renders a view with the page as context, using the full lookup order (kind, type, path, language, output format). v0.166.0+: optional context argument `.Render "_views/card" (dict ...)`. v0.164.0+: VIEW can contain directory paths.

Use `.Render` when the template depends on the page's type or section. Use `partial` for context-independent components.

---

## 5. Go Template Essentials

```go-html-template
{{ .Title }}                          {{/* dot is current context */}}
{{ $.Title }}                         {{/* $ is the template's root context */}}
{{ $x := "a" }}{{ $x = "b" }}         {{/* declare, then assign */}}
{{- trim whitespace -}}
{{/* comment */}}
{{ with .Params.subtitle }}<h2>{{ . }}</h2>{{ else }}<h2>none</h2>{{ end }}
{{ if and .IsPage (not .Draft) }}...{{ else if .IsSection }}...{{ end }}
{{ range $i, $p := .Pages }}{{ $i }}: {{ $p.Title }}{{ else }}No pages{{ end }}
{{ range seq 5 }}{{ . }}{{ end }}
{{ break }} {{ continue }}            {{/* inside range */}}
{{ $m := dict "a" 1 "b" (slice 1 2 3) }}
{{ $s := slice "x" "y" | append "z" }}
{{ index $m "a" }} {{ index hugo.Data.books "historical-fiction" }}
{{ printf "%s-%d" "a" 1 }}
{{ default "fallback" .Params.foo }}
{{ cond .IsHome "home" "other" }}
{{ or .Params.image site.Params.defaultImage }}
{{ isset .Params "foo" }}
{{ .Content | safeHTML }}  {{ $url | safeURL }}  {{ $attr | safeHTMLAttr }}
```

- Pipes pass the value as the LAST argument: `{{ .Title | strings.Truncate 50 }}`.
- `with` rebinds the dot; use `$` to reach the outer context.
- Use `site` (global function) instead of `.Site` when the dot is not a page.
- Global `page` returns the top-level page. Do not use it in shortcodes, partials called from shortcodes, or cached partials.
- `try` catches errors: `{{ with try (expr) }}{{ with .Err }}...{{ else with .Value }}...{{ end }}{{ end }}`.

### Common functions (namespace.Func / alias)

| Area | Functions |
|---|---|
| Collections | `where`, `first`, `last`, `after`, `sort`, `uniq`, `union`, `intersect`, `complement`, `symdiff`, `in`, `group`, `apply`, `delimit`, `seq`, `shuffle`, `merge`, `dict`, `slice`, `append`, `collections.Reverse`, `collections.D` |
| Compare | `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `cond`, `default` |
| Strings | `strings.Contains`, `strings.HasPrefix`, `strings.TrimSpace`, `strings.Replace` (`replace`), `strings.ReplaceRE`, `strings.FindRE`, `strings.Split` (`split`), `strings.Title` (`title`), `strings.ToLower` (`lower`), `strings.Truncate` (`truncate`), `strings.Repeat` |
| Transform | `markdownify`, `plainify`, `htmlEscape`, `htmlUnescape`, `transform.Unmarshal`, `transform.Remarshal`, `transform.Highlight`, `emojify`, `jsonify` |
| URLs | `relURL`, `absURL`, `relLangURL`, `absLangURL`, `urlize`, `anchorize`, `urls.Parse`, `ref`, `relref` |
| Time | `now`, `time.AsTime`, `time.Format` (`dateFormat`), `time.ParseDuration`, `duration` |
| Math | `add`, `sub`, `mul`, `div`, `mod`, `math.Round`, `math.Max`, `math.Min`, `math.Sum` |
| Lang | `T` / `i18n`, `lang.FormatNumber`, `lang.FormatCurrency`, `lang.FormatPercent` |
| Fmt | `print`, `printf`, `println`, `warnf`, `errorf`, `warnidf`, `erroridf` |
| Hugo | `hugo.Sites`, `hugo.Data`, `hugo.Store`, `hugo.IsDevelopment`, `hugo.IsProduction`, `hugo.IsServer`, `hugo.IsMultilingual`, `hugo.Environment`, `hugo.Version` |
| Templates | `templates.Exists`, `templates.Defer`, `templates.Inner`, `templates.Current` |
| Reflect | `reflect.IsMap`, `reflect.IsSlice`, `reflect.IsImageResourceProcessable`, `reflect.IsImageResourceWithMeta` |
| OS | `os.ReadFile` (`readFile`), `os.FileExists`, `os.ReadDir`, `os.Getenv` (restricted by `security.funcs.getenv`) |

`time.Format` accepts Go layouts (`"2006-01-02"`) or localized tokens (`":date_long"`, `":date_medium"`, `":time_short"`).

`getJSON` and `getCSV` were removed. Use `resources.GetRemote` or `resources.Get` + `transform.Unmarshal`.

---

## 6. Page Collections, Filtering, Sorting

```go-html-template
site.Pages                 {{/* all pages, all kinds */}}
site.RegularPages          {{/* kind = page */}}
site.Sections              {{/* top-level sections */}}
site.Taxonomies.tags
.Pages                     {{/* direct children (list pages) */}}
.RegularPages              {{/* direct regular children */}}
.RegularPagesRecursive     {{/* all regular descendants */}}
.Sections                  {{/* child sections */}}
.Parent .Ancestors .CurrentSection .FirstSection
.Next .Prev .NextInSection .PrevInSection
```

Filtering with `where SLICE KEY [OPERATOR] VALUE`:

```go-html-template
{{ where site.RegularPages "Section" "posts" }}
{{ where site.RegularPages "Type" "in" (slice "posts" "notes") }}
{{ where site.RegularPages "Params.featured" true }}
{{ where site.RegularPages "Date" "ge" (now.AddDate -1 0 0) }}
{{ where site.RegularPages "Params.tags" "intersect" (slice "go") }}
{{ where site.RegularPages "Title" "like" `^Hugo` }}
{{ where (where site.RegularPages "Section" "posts") "Draft" false }}
```

Operators: `=`/`eq`, `!=`/`ne`, `>=`, `>`, `<=`, `<`, `in`, `not in`, `intersect`, `like` (regex). Comparison is type-strict: `"123" "eq" 123` is false.

Sort and group:

```go-html-template
{{ range .Pages.ByDate.Reverse }}...{{ end }}
{{ range .Pages.ByWeight }}  {{ range .Pages.ByTitle }}  {{ range .Pages.ByLastmod }}
{{ range .Pages.ByParam "rating" }}
{{ range sort .Pages "Params.rating" "desc" }}
{{ range .Pages.Limit 5 }}
{{ range .Pages.GroupByDate "January 2006" }}
  <h2>{{ .Key }}</h2>
  {{ range .Pages }}<a href="{{ .RelPermalink }}">{{ .Title }}</a>{{ end }}
{{ end }}
{{ range .Pages.GroupByParam "series" }}...{{ end }}
{{ with site.RegularPages.Related . }}{{ range first 5 . }}...{{ end }}{{ end }}
```

Default page sort: weight, date (desc), linkTitle, file path.

Get a specific page: `site.GetPage "/posts/my-post"` (from content root). `.GetPage "../other"` resolves relative to current page. Returns nil if not found; errors if ambiguous.

---

## 7. Partials and Partial Decorators

Partials live in `layouts/_partials/`. Call without the `_partials/` prefix. Partials do not use the lookup order (not context-aware).

```go-html-template
{{ partial "header.html" . }}
{{ partial "card.html" (dict "page" . "class" "featured") }}   {{/* inside: .page.Title, .class */}}
{{ partialCached "footer.html" . }}                            {{/* cached once per build */}}
{{ partialCached "nav.html" . .Section }}                      {{/* cached per variant key */}}
```

Return a value (any type):

```go-html-template
{{/* layouts/_partials/funcs/reading-label.html */}}
{{ $m := .ReadingTime }}
{{ return cond (eq $m 1) "1 minute" (printf "%d minutes" $m) }}
```

```go-html-template
{{ $label := partial "funcs/reading-label.html" . }}
```

Relative paths (v0.167.0+), only inside partials: `{{ partial "./image.html" . }}`, `{{ partial "../footer.html" . }}`.

Inline partials (defined in the same file):

```go-html-template
{{ partial "inline/walk.html" (dict "page" $page "entries" .) }}
{{ define "_partials/inline/walk.html" }}...{{ end }}
```

Check before calling a dynamic path:

```go-html-template
{{ $p := printf "headers/%s.html" .Type }}
{{ if templates.Exists (printf "_partials/%s" $p) }}{{ partial $p . }}{{ else }}{{ partial "headers/default.html" . }}{{ end }}
```

### Partial decorators (v0.154.0+)

A partial wraps content passed in a `with` block. Inside the partial, `templates.Inner` renders the wrapped content.

```go-html-template
{{/* layouts/_partials/components/card.html */}}
<div class="card">
  {{ templates.Inner . }}
</div>
```

```go-html-template
{{ with partial "components/card.html" . }}
  <h2>{{ .Title }}</h2>
{{ end }}
```

`templates.Inner` takes a context argument, so the partial can change what the inner block sees. Decorators can nest.

---

## 8. Shortcodes

Templates in `layouts/_shortcodes/NAME.html`. Call in content:

```md
{{< figure src="/images/a.jpg" alt="A kitten" caption="Kitten" >}}
{{< note type="warning" >}}This is **raw** inner content.{{< /note >}}
{{% note %}}Inner content rendered as **Markdown** before page rendering.{{% /note %}}
{{< youtube 0RKpf3rK57I >}}
{{< qr text="https://gohugo.io" />}}
```

- `{{< >}}` (standard): output merged after Markdown rendering. Headings inside are not in the TOC.
- `{{% %}}` (Markdown notation): processed before Markdown rendering. Headings inside appear in the TOC.
- Arguments are named or positional, never both in one call. Values are scalars. Quote values with spaces. Raw string literals (backticks) allow multiline.

```go-html-template
{{/* layouts/_shortcodes/note.html */}}
{{ $type := or (.Get "type") "info" }}
<aside class="note note-{{ $type }}">
  {{ .Inner | .Page.RenderString (dict "display" "block") }}
</aside>
```

```go-html-template
{{/* layouts/_shortcodes/img.html */}}
{{- with .Get "path" }}
  {{- with $r := $.Page.Resources.Get . }}
    {{- with $r.Process (printf "resize %dx webp" ($.Get "width")) }}
      <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="{{ or ($.Get "alt") "" }}">
    {{- end }}
  {{- else }}
    {{- warnf "The %q shortcode was unable to find %s: see %s" $.Name . $.Position }}
  {{- end }}
{{- else }}
  {{- errorf "The %q shortcode requires a 'path' argument: see %s" .Name .Position }}
{{- end -}}
```

Shortcode methods: `.Get KEY|INDEX`, `.Params`, `.IsNamedParams`, `.Inner`, `.InnerDeindent`, `.Name`, `.Ordinal`, `.Parent`, `.Page`, `.Site`, `.Position`, `.Store`, `.Ref`, `.RelRef`.

Embedded shortcodes: `details`, `figure`, `highlight`, `instagram`, `param`, `qr`, `ref`, `relref`, `vimeo`, `x`, `youtube`. Removed in v0.156.0: `gist`, `twitter`, `tweet`, `twitter_simple` (use `x`). `comment` is deprecated (use HTML comments).

Inline shortcodes (`{{< name.inline >}}...{{< /name.inline >}}`) require `security.enableInlineShortcodes = true`.

---

## 9. Render Hooks

Templates in `layouts/_markup/` (or `layouts/<path>/_markup/`) override Markdown rendering.

| Hook file | Markdown element | Key context |
|---|---|---|
| `render-link.html` | links | `.Destination`, `.Text`, `.PlainText`, `.Title`, `.Page`, `.PageInner`, `.Ordinal` |
| `render-image.html` | images | `.Destination`, `.Text`, `.Title`, `.Attributes`, `.IsBlock`, `.Page` |
| `render-heading.html` | headings | `.Level`, `.Anchor`, `.Text`, `.PlainText`, `.Attributes` |
| `render-codeblock.html` / `render-codeblock-LANG.html` | fenced code | `.Type`, `.Inner`, `.Attributes`, `.Options`, `.Position` |
| `render-blockquote.html` | blockquotes / alerts | `.Type`, `.AlertType`, `.AlertTitle`, `.Text` |
| `render-table.html` | tables | `.THead`, `.TBody`, `.Attributes` |
| `render-passthrough.html` | passthrough (math) | `.Inner`, `.Type` |

Remove leading and trailing whitespace in inline hooks with `{{- -}}`.

```go-html-template
{{/* layouts/_markup/render-link.html */}}
{{- $u := urls.Parse .Destination -}}
{{- $href := .Destination -}}
{{- if and (not $u.IsAbs) $u.Path -}}
  {{- with or (.PageInner.GetPage $u.Path) (.PageInner.Resources.Get $u.Path) -}}
    {{- $href = .RelPermalink -}}
    {{- with $u.Fragment }}{{ $href = printf "%s#%s" $href . }}{{ end -}}
  {{- end -}}
{{- end -}}
<a href="{{ $href | safeURL }}"
  {{- with .Title }} title="{{ . }}"{{ end -}}
  {{- if $u.IsAbs }} rel="external"{{ end -}}
>{{- .Text -}}</a>
{{- /* chomp trailing newline */ -}}
```

```go-html-template
{{/* layouts/_markup/render-heading.html */}}
<h{{ .Level }} id="{{ .Anchor }}">
  {{- .Text -}}
  <a class="anchor" href="#{{ .Anchor }}" aria-label="Link">#</a>
</h{{ .Level }}>
```

```go-html-template
{{/* layouts/_markup/render-codeblock-mermaid.html */}}
<pre class="mermaid">{{ .Inner | htmlEscape | safeHTML }}</pre>
{{ .Page.Store.Set "hasMermaid" true }}
```

Then in the base template, after `.Content` is rendered: `{{ if .Store.Get "hasMermaid" }}<script ...></script>{{ end }}`.

Embedded link and image hooks resolve page and resource destinations. Control with `markup.goldmark.renderHooks.link.useEmbedded` / `image.useEmbedded` (`auto|never|always|fallback`). `enableDefault` is deprecated.

Raw HTML in Markdown requires `markup.goldmark.renderer.unsafe = true` (only for trusted content).

---

## 10. Hugo Pipes and Resources

Global resources come from `assets/` (and mounts): `resources.Get`, `resources.GetMatch`, `resources.Match`, `resources.ByType`. Page resources come from bundles: `.Resources.Get`. Remote: `resources.GetRemote`.

A resource is published only when you call `.RelPermalink`, `.Permalink`, or `.Publish`.

### CSS with css.Build (v0.158.0+, esbuild)

Bundles `@import`, transforms syntax, adds vendor prefixes, minifies.

```go-html-template
{{/* layouts/_partials/head/css.html */}}
{{ with resources.Get "css/main.css" }}
  {{ $opts := dict "minify" (not hugo.IsDevelopment) "sourceMap" (cond hugo.IsDevelopment "linked" "none") }}
  {{ with . | css.Build $opts }}
    {{ if hugo.IsDevelopment }}
      <link rel="stylesheet" href="{{ .RelPermalink }}">
    {{ else }}
      {{ with . | fingerprint }}
        <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

Options include `minify`, `sourceMap`, `target`, `externals`, `loaders`, `importContext` (v0.165.0+).

### Sass

Use Dart Sass (install the `sass` binary). Embedded LibSass is deprecated since v0.153.0.

```go-html-template
{{ with resources.Get "sass/main.scss" }}
  {{ $opts := dict
    "transpiler" "dartsass"
    "outputStyle" (cond hugo.IsDevelopment "expanded" "compressed")
    "enableSourceMap" hugo.IsDevelopment
    "includePaths" (slice "node_modules/bootstrap/scss")
  }}
  {{ with . | css.Sass $opts }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ end }}
{{ end }}
```

### Tailwind CSS (v4+)

Install via npm: `npm install --save-dev tailwindcss @tailwindcss/cli`. The standalone binary is not supported since v0.161.0.

```toml
[build.buildStats]
enable = true
[[build.cachebusters]]
source = 'assets/notwatching/hugo_stats\.json'
target = 'css'
[[build.cachebusters]]
source = '(postcss|tailwind)\.config\.js'
target = 'css'
[[module.mounts]]
source = 'assets'
target = 'assets'
[[module.mounts]]
disableWatch = true
source = 'hugo_stats.json'
target = 'assets/notwatching/hugo_stats.json'
```

```css
/* assets/css/main.css */
@import "tailwindcss";
@source "hugo_stats.json";
```

```go-html-template
{{/* layouts/baseof.html head: defer until hugo_stats.json is complete */}}
{{ with (templates.Defer (dict "key" "global")) }}
  {{ partial "css.html" . }}
{{ end }}
```

```go-html-template
{{/* layouts/_partials/css.html */}}
{{ with resources.Get "css/main.css" }}
  {{ with . | css.TailwindCSS (dict "minify" (not hugo.IsDevelopment)) }}
    {{ if hugo.IsDevelopment }}
      <link rel="stylesheet" href="{{ .RelPermalink }}">
    {{ else }}
      {{ with . | fingerprint }}
        <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

`templates.Defer` notes: works only with `with`; outer variables are not visible inside (pass with `"data"`); do not call it from a `partialCached` partial. It replaces deprecated `resources.PostProcess`.

### JavaScript with js.Build (esbuild)

```go-html-template
{{ with resources.Get "js/main.js" }}
  {{ $opts := dict
    "minify" (not hugo.IsDevelopment)
    "sourceMap" (cond hugo.IsDevelopment "linked" "none")
    "format" "esm"
    "params" (dict "api" site.Params.api)
  }}
  {{ with . | js.Build $opts }}
    {{ if hugo.IsDevelopment }}
      <script type="module" src="{{ .RelPermalink }}"></script>
    {{ else }}
      {{ with . | fingerprint }}
        <script type="module" src="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous"></script>
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

- Supports TypeScript and JSX. Imports like `my/module` resolve in `assets/my/module/index.{js,ts,tsx,jsx}`. Relative imports resolve from the current file. Node packages resolve from `node_modules` (run `npm install` first).
- `import * as params from '@params'` reads the `params` option.
- `js.Batch` builds multiple entry points with shared chunks.

### Other pipes

```go-html-template
{{ $js := slice (resources.Get "js/a.js") (resources.Get "js/b.js") | resources.Concat "js/bundle.js" }}
{{ $r := resources.Get "x.css" | minify | fingerprint "sha384" }}
{{ $r := resources.FromString "robots.txt" "User-agent: *" }}
{{ $r := resources.Get "tpl/config.js" | resources.ExecuteAsTemplate "js/config.js" . }}
{{ $r := resources.Get "css/main.css" | css.PostCSS }}
{{ $styles := css.ChromaStyles (dict "style" "monokai") }}
```

### Remote resources

```go-html-template
{{ $url := "https://example.org/api/data.json" }}
{{ with try (resources.GetRemote $url (dict "headers" (dict "Authorization" "Bearer x") "timeout" "30s")) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ $data := . | transform.Unmarshal }}
    {{ range $data.items }}<li>{{ .name }}</li>{{ end }}
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

Use `try`, not `.Err` on the resource (removed in v0.141.0).

---

## 11. Image Processing

```go-html-template
{{ with .Resources.Get "cover.jpg" }}
  {{ with .Resize "800x webp q80" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
{{ $img.Fill "600x400 Center" }}
{{ $img.Fit "600x400" }}
{{ $img.Crop "200x200 TopRight" }}
{{ $img.Process "crop 200x200 TopRight webp q50" }}  {{/* Process needs an action to change size */}}
{{ $img.Process "r90" }}                              {{/* rotate 90 counter-clockwise */}}
{{ $img | images.Filter (images.GaussianBlur 6) images.Grayscale }}
{{ $img | images.Filter images.AutoOrient }}
```

Specification tokens (space-delimited, any order):
- Action (Process only): `crop`, `fill`, `fit`, `resize`
- Dimensions: `600x400`, `600x`, `x400` (crop/fill/fit need both)
- Anchor: `TopLeft`, `Top`, `TopRight`, `Left`, `Center`, `Right`, `BottomLeft`, `Bottom`, `BottomRight`, `Smart`
- Format: `avif`, `bmp`, `gif`, `jpeg`, `png`, `tiff`, `webp`
- Quality: `q1`..`q100`; compression `lossy`/`lossless` and hint `photo|picture|drawing|icon|text` (AVIF, WebP)
- Rotation: `r90`, `r-45`
- Background: `#ffffff`
- Resampling filter: `box`, `lanczos`, `catmullRom`, `linear`, `nearestNeighbor`

Responsive srcset:

```go-html-template
{{ with .Resources.Get "hero.jpg" }}
  {{ $sm := .Resize "480x webp" }}
  {{ $md := .Resize "960x webp" }}
  {{ $lg := .Resize "1600x webp" }}
  <img srcset="{{ $sm.RelPermalink }} 480w, {{ $md.RelPermalink }} 960w, {{ $lg.RelPermalink }} 1600w"
       sizes="(max-width: 600px) 480px, 960px"
       src="{{ $md.RelPermalink }}" width="{{ $md.Width }}" height="{{ $md.Height }}" alt="">
{{ end }}
```

- Check processability with `reflect.IsImageResourceProcessable` (SVG is not processable).
- Metadata: use `.Meta` (v0.155.3+; Exif, IPTC, XMP) on the original image. `.Exif` is deprecated. Check with `reflect.IsImageResourceWithMeta`.
- Config defaults go in `[imaging]` with format-specific keys: `[imaging.jpeg] quality`, `[imaging.webp] quality|compression|hint`, `[imaging.avif] ...`. Top-level `imaging.quality`, `imaging.hint`, `imaging.compression` are deprecated (v0.163.0).

---

## 12. Menus, Taxonomies, Pagination, Data, i18n

### Menus

```toml
[[menus.main]]
name = 'Products'
pageRef = '/products'
weight = 10
identifier = 'products'
[[menus.main]]
name = 'Docs'
url = 'https://docs.example.org'
weight = 20
```

Or in front matter `[menus.main] weight = 10`, or automatic with `sectionPagesMenu = 'main'`.

```go-html-template
{{/* layouts/_partials/menu.html; call: partial "menu.html" (dict "menuID" "main" "page" .) */}}
{{- $page := .page }}
{{- with index site.Menus .menuID }}
  <nav><ul>{{ partial "inline/menu/walk.html" (dict "page" $page "entries" .) }}</ul></nav>
{{- end }}
{{- define "_partials/inline/menu/walk.html" }}
  {{- $page := .page }}
  {{- range .entries }}
    {{- $active := or ($page.IsMenuCurrent .Menu .) ($page.HasMenuCurrent .Menu .) }}
    <li>
      <a href="{{ .URL }}"{{ if $active }} aria-current="page"{{ end }}>{{ or (T .Identifier) .Name }}</a>
      {{- with .Children }}<ul>{{ partial "inline/menu/walk.html" (dict "page" $page "entries" .) }}</ul>{{ end }}
    </li>
  {{- end }}
{{- end }}
```

### Taxonomies

Defaults: `tag = 'tags'`, `category = 'categories'`. Defining `[taxonomies]` replaces the defaults; list all you need (singular = plural).

```toml
[taxonomies]
tag = 'tags'
series = 'series'
```

```go-html-template
{{/* term list on a page */}}
{{ with .GetTerms "tags" }}{{ range . }}<a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>{{ end }}{{ end }}
{{/* tag cloud */}}
{{ range site.Taxonomies.tags.ByCount }}<a href="{{ .Page.RelPermalink }}">{{ .Page.LinkTitle }} ({{ .Count }})</a>{{ end }}
```

In `taxonomy.html`, `.Pages` are term pages. In `term.html`, `.Pages` are content pages with that term.

### Pagination

Paginate only in home, section, taxonomy, term templates. Call `.Paginate` or `.Paginator` once per page (results are cached; the first call wins).

```go-html-template
{{ $paginator := .Paginate (where site.RegularPages "Section" "posts").ByDate.Reverse 10 }}
{{ range $paginator.Pages }}<h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>{{ end }}
{{ partial "pagination.html" . }}
```

Config: `[pagination] pagerSize = 10`, `path = 'page'`. The old `paginate` key is replaced by `pagination.pagerSize`.

### Data

```go-html-template
{{ range sort hugo.Data.books.fiction "title" }}{{ .title }}{{ end }}
{{ range where hugo.Data.books.fiction "isbn" "978-0140443530" }}...{{ end }}
{{ with resources.Get "data/products.csv" }}{{ $rows := . | transform.Unmarshal (dict "delimiter" ",") }}{{ end }}
```

- `hugo.Data` replaces `.Site.Data` (v0.156.0). Supports JSON, TOML, YAML, XML. Do not put CSV in `data/`; use a resource + `transform.Unmarshal`.
- Large or rarely used data: use global/page resources instead of `data/` (data stays in memory).

### Store (state)

```go-html-template
{{ .Store.Set "k" "v" }} {{ .Store.Add "count" 1 }} {{ .Store.SetInMap "m" "key" "val" }} {{ .Store.Get "k" }}
{{ hugo.Store.Set "global" true }}      {{/* project scope */}}
{{ site.Store.Set "x" 1 }}               {{/* site scope */}}
{{ $local := newScratch }}               {{/* template-local */}}
```

Values set in shortcodes or render hooks exist only after content renders. Force rendering first: `{{ $noop := .Content }}` then `.Store.Get`.

### i18n

```toml
# i18n/en.toml
read_more = 'Read more'
[day]
one = '{{ . }} day'
other = '{{ . }} days'
```

```go-html-template
{{ T "read_more" }}  {{ T "day" 3 }}
{{ .Date | time.Format ":date_long" }}  {{ 1234.5 | lang.FormatNumber 2 }}
```

---

## 13. Configuration

```toml
# hugo.toml
baseURL = 'https://example.org/'
title = 'My Site'
locale = 'en-US'                 # not languageCode (deprecated v0.158.0)
theme = ['my-theme']             # left has precedence
mainSections = ['posts']
enableRobotsTXT = true
summaryLength = 70

[params]
description = 'Site description'
[params.author]
name = 'Jane'

[permalinks.page]
posts = '/:year/:month/:slug/'
[permalinks.section]
posts = '/blog/'

[outputs]
home = ['html', 'rss', 'json']   # first is primary output format

[markup.goldmark.renderer]
unsafe = false
[markup.highlight]
noClasses = false                # use css.ChromaStyles for classes
[markup.tableOfContents]
startLevel = 2
endLevel = 3

[build.cleanDestinationDir]
enable = true

[security.exec]
allow = ['^(dart-)?sass$', '^go$', '^git$', '^node$', '^postcss$', '^tailwindcss$']

[module]
[[module.imports]]
path = 'github.com/user/theme'
[[module.mounts]]
source = 'assets'
target = 'assets'
[[module.mounts]]
source = 'node_modules/bootstrap/scss'
target = 'assets/scss/bootstrap'
files = ['! **/*.map']           # replaces includeFiles/excludeFiles (v0.153.0)
```

- Access params: `site.Params.description`, `site.Params.author.name`.
- Permalink tokens: `:year`, `:month`, `:monthname`, `:day`, `:weekday`, `:weekdayname`, `:yearday`, `:section`, `:sectionslug`, `:sections`, `:sectionslugs`, `:title`, `:slug`, `:contentbasename`, `:slugorcontentbasename`. Front matter `url` overrides permalinks.
- Permalinks array form (v0.161.0+): `[[permalinks]] pattern = '...'` with `[permalinks.target]` page matcher.
- Page matcher keys (for `cascade.target`, permalinks, segments): `path` (glob, for example `{/books,/books/**}`), `kind`, `environment`, `sites` (v0.153.0+; replaces `lang`).
- Cascade: `[cascade.params]` in config or front matter; array form `[[cascade]]` with `[cascade.target]`.
- Custom output format example (JSON search index): define `layouts/home.json` and add `json` to `outputs.home`.
- `[security] allowContent` (v0.162.0+): HTML and Org content files are denied by default.

### Multilingual and the sites matrix

```toml
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = false
[languages.en]
label = 'English'
locale = 'en-US'
weight = 1
title = 'My Site'
[languages.de]
label = 'Deutsch'
locale = 'de-DE'
direction = 'ltr'
weight = 2
title = 'Meine Seite'
contentDir = 'content/de'        # translation by directory
```

- Translation by file name: `about.md`, `about.de.md`. Link translations with matching paths or `translationKey`.
- Language fields: `label`, `locale`, `direction`, `weight`, `title`, `disabled`. Deprecated: `languageCode`, `languageName`, `languageDirection`.
- Template: `site.Language.Name` (key), `.Label`, `.Locale`, `.Direction`. Deprecated: `.Lang`, `.LanguageCode`, `.LanguageName`, `.LanguageDirection`, `.Weight`.
- Language switcher: `{{ range .Rotate "language" }}<a href="{{ .RelPermalink }}" hreflang="{{ .Language.Locale }}">{{ .Language.Label }}</a>{{ end }}` (v0.153.0+), or `.Translations` / `.AllTranslations`.
- Dimensions (v0.153.0+): languages, `[versions]`, and `[roles]`. Each combination is a site. `hugo.Sites` lists all; `hugo.Sites.Default` is the default site. Restrict pages with front matter `[sites.matrix]` (`languages`, `versions`, `roles` globs) and `[sites.complements]`.

---

## 14. Deprecated and Removed: Do Not Use

| Do not use | Use instead | Since |
|---|---|---|
| `layouts/_default/`, `layouts/partials/`, `layouts/shortcodes/` | `layouts/`, `layouts/_partials/`, `layouts/_shortcodes/` | 0.146.0 |
| `layouts/index.html` | `layouts/home.html` | 0.146.0 |
| `list-baseof.html` style | `baseof.list.html` | 0.146.0 |
| `.Site.Data` | `hugo.Data` | 0.156.0 |
| `.Site.Sites`, `.Page.Sites` | `hugo.Sites` | 0.156.0 |
| `.Site.Languages`, `.Site.BuildDrafts`, `.Site.AllPages` | see discourse.gohugo.io/t/56732 (`hugo.Sites`, `.Rotate`, `site.Pages`) | 0.156.0 |
| `.Page.IsNode` | `.IsBranch` or `not .IsPage` | 0.163.0 |
| `.Scratch` (page, shortcode) | `.Store` | 0.138.0 / 0.139.0 |
| `.Err` on remote resources | `try` | 0.141.0 (removed) |
| `.Exif` | `.Meta` | 0.155.0 |
| `resources.PostProcess` | `templates.Defer` | 0.164.0 |
| `getJSON`, `getCSV` | `resources.GetRemote` + `transform.Unmarshal` | removed |
| LibSass (`transpiler` default) | `"transpiler" "dartsass"` | 0.153.0 |
| Tailwind standalone binary | npm `@tailwindcss/cli` | 0.161.0 |
| `site.Language.Lang/LanguageCode/LanguageName/LanguageDirection/Weight` | `.Name`, `.Locale`, `.Label`, `.Direction` | 0.158.0 |
| config `languageCode`, `languageName`, `languageDirection` | `locale`, `label`, `direction` | 0.158.0 |
| permalink `:filename`, `:slugorfilename` | `:contentbasename`, `:slugorcontentbasename` | 0.144.0 |
| page matcher / mount `lang` | `sites` | 0.153.0 |
| mount `includeFiles`, `excludeFiles` | `files` | 0.153.0 |
| front matter `_build`, `cascade._target` | `build`, `cascade.target` | 0.145.0 / 0.156.0 |
| top-level `cleanDestinationDir` config | `build.cleanDestinationDir.enable` | 0.167.0 |
| top-level `minify` / `minifyOutput` config | `minify.minifyOutput` | 0.150.0 |
| `renderHooks.*.enableDefault` | `renderHooks.*.useEmbedded` | 0.148.0 |
| `imaging.quality/hint/compression` | `imaging.jpeg/webp/avif.*` | 0.163.0 |
| module `extended` requirement | none (WebP in all editions; Dart Sass) | 0.153.0 |
| shortcodes `gist`, `twitter`, `tweet` | `x`, or custom | removed 0.156.0 |
| `.Data.Pages` | `.Pages`, `.RegularPages` | legacy |
| `hugo new site` | `hugo new project` (`site` still an alias) | current |

---

## 15. Common Mistakes

1. Using old directories (`_default`, `partials`, `shortcodes`). Hugo maps some old names, but write the new ones.
2. Adding non-`define` content to a template that should use `baseof.html`. Hugo then skips the base template.
3. Losing context inside `range`/`with`. Use `$` or assign `{{ $page := . }}` first.
4. Passing no context to a partial (`{{ partial "x.html" }}`). The partial gets nil.
5. Calling `.Paginate` twice, or in a partial before the main call, with different arguments.
6. Using the global `page` function in shortcodes or cached partials.
7. Using `partialCached` for content that varies by page without a variant key.
8. Comparing values of different types in `where` (`"1"` vs `1`).
9. Expecting `public/` to be cleaned between builds.
10. Forgetting `{{- -}}` in inline render hooks, which adds stray whitespace.
11. Reading `.Store` values set by shortcodes or hooks before `.Content` is rendered.
12. Using `{{< >}}` when inner Markdown headings must appear in the TOC (use `{{% %}}`).
13. Calling `templates.Defer` without `with`, or inside a `partialCached` partial.
14. Defining `[taxonomies]` with only a new taxonomy and losing `tags`/`categories`.
15. Using `safeHTML` on untrusted input.
