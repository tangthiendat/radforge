# HTML Artifacts

How to write a spec, plan, or saved report as HTML. The workflow contract's Artifact Format rule decides whether to use HTML at all; this file only covers how.

HTML is the default because a long artifact is easier to read, scan, and share as a page: real tables, color, diagrams, and navigation instead of a long Markdown file. It must stay just as easy for an agent to resume.

## File

- one `.html` file next to where the Markdown version would go, with the same focused filename
- self-contained: inline `<style>`, inline SVG, no external scripts, stylesheets, fonts, images, or trackers, so it works offline and stays durable
- start with `<!doctype html>`, `<meta charset="utf-8">`, a viewport meta, and a short `<title>` matching the `<h1>`
- never include secrets, tokens, or private environment values

## Structure

- one `<h1>` for the artifact title
- one `<h2>` per template heading, with the same text and order as the skill's Markdown template; keep sub-headings such as task names or severity groups as `<h3>`
- every template rule still applies: no placeholders left, write `none` with a reason when a field is not needed
- use semantic elements: `<ul>`/`<ol>` for lists, `<table>` for comparisons, checks, and file maps, `<code>` for paths and commands, `<pre><code>` for snippets with `<`, `>`, and `&` escaped

## Agent Readability

- all content is in the static HTML; JavaScript is optional and only enhances (collapse, tabs, copy button)
- never put information only in an image, a color, a tooltip, or a script-generated element
- give every diagram text labels and a `<title>`; state its key facts in nearby text too
- keep file paths and commands as plain text so `grep` and a resuming agent find them
- edit the file in place when updating status, approval, or task progress

## Visual Guidance

- use it where it adds signal: a status or severity table, a diagram, an option-comparison grid, a before/after layout
- use a light theme by default, even when the reader's system is in dark mode; add a dark theme only when the user asks, as a `prefers-color-scheme: dark` block that redefines the color variables
- define colors as CSS variables so a theme change only touches the variables
- pair every status color with a text label such as `High`, `pass`, or `blocked`
- keep a readable width (about 860px), work at phone width, and stay legible when printed
- optimize for someone reading it once; put the outcome or verdict near the top, then details

## Diagrams

Add a diagram when it shows flow, dependency, state, or a before/after faster than prose. Skip it when it would only repeat a list.

| Artifact | Diagram that usually earns its place |
| --- | --- |
| spec | architecture or data-flow diagram of the proposed design; alternatives side by side; a UI mockup when UI changes |
| plan | task or phase dependency diagram with checkpoints marked; data flow of the change when it crosses components |
| review | the affected code path with findings marked by severity; annotated diff snippets with margin notes |
| validation report | the checks in run order, from narrowest to broadest, each marked `pass`, `fail`, or `skipped` |
| migration | current → transitional → target state; cutover and rollback timeline |
| brainstorming comparison | a grid of options, each labeled with its main tradeoff; a small mockup per option when the choice is visual |

Rules:

- hand-written inline `<svg>` with `viewBox`, `width="100%"`, `role="img"`, and a `<title>`; no Mermaid or other render libraries, since they need external scripts
- draw the real mechanism with the actual component, file, or step names, not generic boxes
- use `currentColor` and CSS variables for strokes and fills so diagrams follow the theme; keep text colors at 4.5:1 contrast or better against their background
- give every `id` inside an SVG (markers, gradients) a name unique to that diagram, such as `arrow-request-flow`, so several diagrams on one page do not collide
- label every node in text; when color encodes severity or status, add the text label and a small legend
- keep each diagram to about 12 nodes; split a larger one by phase or component
- wrap it in `<figure>` with a one-sentence `<figcaption>` stating the takeaway, so readers and agents get the point without parsing the SVG

Flow diagram:

```html
<figure>
<svg viewBox="0 0 560 90" width="100%" role="img">
  <title>Request flow: client, rate limiter, API handler</title>
  <defs><marker id="arrow-request-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <rect x="10" y="25" width="140" height="40" rx="6"/>
    <rect x="210" y="25" width="140" height="40" rx="6"/>
    <rect x="410" y="25" width="140" height="40" rx="6"/>
    <line x1="150" y1="45" x2="208" y2="45" marker-end="url(#arrow-request-flow)"/>
    <line x1="350" y1="45" x2="408" y2="45" marker-end="url(#arrow-request-flow)"/>
  </g>
  <g fill="currentColor" font-size="14" text-anchor="middle">
    <text x="80" y="50">Client</text><text x="280" y="50">Rate limiter</text><text x="480" y="50">API handler</text>
  </g>
</svg>
<figcaption>Every request passes the limiter before it reaches the handler.</figcaption>
</figure>
```

Annotated diff with a margin note:

```html
<div class="diff">
<pre><code>src/limiter.ts:42
<span class="del">- if (count &gt; limit) {</span>
<span class="add">+ if (count &gt;= limit) {</span></code></pre>
<aside class="note high"><strong>High · blocking</strong> Off-by-one lets one extra request through per window.</aside>
</div>
```

## Skeleton

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Artifact Title</title>
<style>
  :root { --bg:#fbfbf9; --fg:#1d1f21; --muted:#5f6368; --line:#e3e3df; --code:#f1f1ed; --add:#1a7f37; --del:#cf222e; }
  :root { color-scheme:light; }
  body { background:var(--bg); color:var(--fg); font:16px/1.6 system-ui, sans-serif; margin:0; padding:2rem 1rem; }
  main { max-width:860px; margin:0 auto; }
  h2 { border-bottom:1px solid var(--line); padding-bottom:.25rem; }
  code { background:var(--code); padding:.1em .35em; border-radius:4px; }
  table { border-collapse:collapse; width:100%; } th, td { border:1px solid var(--line); padding:.4rem .6rem; text-align:left; }
  figure { margin:1.5rem 0; } figcaption { color:var(--muted); font-size:.9em; } svg { color:var(--fg); }
  .diff { display:grid; grid-template-columns:minmax(0,2fr) minmax(0,1fr); gap:1rem; align-items:start; }
  .diff pre { overflow-x:auto; margin:0; } .add { color:var(--add); } .del { color:var(--del); }
  .note { border-left:4px solid var(--muted); padding:.25rem .75rem; } .note.high { border-color:var(--del); } .note.low { border-color:var(--add); }
  @media (max-width:640px) { .diff { grid-template-columns:1fr; } }
</style>
</head>
<body>
<main>
<h1>Artifact Title</h1>
<h2>First Template Heading</h2>
<ul><li>content</li></ul>
</main>
</body>
</html>
```

## Markdown Fallback

When the Artifact Format rule selects Markdown, write the skill's Markdown template as-is. The headings and content rules are the same; only the presentation changes.
