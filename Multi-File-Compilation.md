# Multi-File Compilation

Most real LaTeX documents reference external files — images, bibliography files, custom classes, fonts. Use `fileEntry()` to bundle them with your compilation request.

## Basic Usage

```ts
import { FormaTexClient, fileEntry } from "formatex-sdk";
import { readFileSync } from "fs";

const client = new FormaTexClient(process.env.FORMATEX_API_KEY!);

const result = await client.compile(latex, {
  files: [
    fileEntry("logo.png",  readFileSync("assets/logo.png")),
    fileEntry("refs.bib",  readFileSync("references.bib")),
    fileEntry("custom.cls", readFileSync("styles/custom.cls")),
  ],
});
```

The `name` must exactly match what your LaTeX source references:

```latex
\usepackage{graphicx}
\includegraphics{logo.png}   % ← must match fileEntry("logo.png", ...)
\bibliography{refs}           % ← matches refs.bib
```

## `fileEntry()` accepts

| Input type | Behaviour |
|------------|-----------|
| `Buffer` (from `readFileSync`) | Auto base64-encodes |
| `string` | Treated as already base64-encoded |

```ts
// From disk (most common)
fileEntry("image.png", readFileSync("image.png"))

// Already base64
fileEntry("data.csv", "Y29sdW1uMSxjb2x1bW4yCg==")
```

## Common Patterns

### Figure from disk

```ts
import { readFileSync } from "fs";
import { join } from "path";

const result = await client.compile(latex, {
  engine: "pdflatex",
  files: [
    fileEntry("figure1.pdf", readFileSync(join(__dirname, "figs/figure1.pdf"))),
    fileEntry("figure2.png", readFileSync(join(__dirname, "figs/figure2.png"))),
  ],
});
```

### BibTeX references

```ts
files: [
  fileEntry("refs.bib", readFileSync("bibliography.bib")),
]
```

Tip: use `latexmk` or set `runs: 3` with BibTeX to ensure cross-references resolve:

```ts
const result = await client.compile(latex, {
  engine: "pdflatex",
  runs: 3,
  files: [fileEntry("refs.bib", readFileSync("refs.bib"))],
});
```

### Custom class or style file

```ts
files: [
  fileEntry("myjournal.cls", readFileSync("styles/myjournal.cls")),
  fileEntry("mypackage.sty", readFileSync("styles/mypackage.sty")),
]
```

## Size Limits

File size limits are plan-dependent. Check your plan at [app.formatex.io/billing](https://app.formatex.io/billing).

- Files are base64-encoded in the JSON body — a 1 MB binary becomes ~1.33 MB in the request
- For very large assets, compress images before attaching

## Subdirectories

If your LaTeX references files in subdirectories, include the path in the `name`:

```latex
\includegraphics{figures/chart.png}
```

```ts
fileEntry("figures/chart.png", readFileSync("figures/chart.png"))
```
