# Engines

FormaTex supports four TeX engines. Choose based on what your document needs.

## Quick Decision

```
Does your document use Unicode / non-Latin scripts?  → xelatex or lualatex
Does it use Lua scripting or complex font control?   → lualatex
Does it need multiple passes automatically?          → latexmk
Otherwise (simplest, fastest)                       → pdflatex (default)
Not sure?                                           → compileSmart() auto-detects
```

## pdflatex (default)

The fastest and most compatible engine. Use for standard English documents.

```ts
await client.compile(latex, { engine: "pdflatex" });
```

- ✅ Fastest compilation
- ✅ Widest package compatibility
- ❌ Limited Unicode support (use `inputenc` + `fontenc` for accents)
- ❌ No system font access

## xelatex

Use when you need Unicode, Arabic, CJK, or system fonts.

```ts
await client.compile(latex, { engine: "xelatex" });
```

```latex
\usepackage{fontspec}
\setmainfont{Times New Roman}
```

- ✅ Full Unicode support
- ✅ Access to system fonts via `fontspec`
- ✅ Better multilingual support
- ❌ Slower than pdflatex
- ❌ Some packages incompatible (e.g. `microtype` has reduced support)

## lualatex

Like xelatex but with embedded Lua scripting.

```ts
await client.compile(latex, { engine: "lualatex" });
```

- ✅ Full Unicode support
- ✅ Lua scripting in your document (`\directlua{}`)
- ✅ Best font handling (`fontspec`)
- ❌ Slowest engine
- ❌ Some packages incompatible

## latexmk

A wrapper that runs the correct engine multiple passes automatically. Resolves cross-references, bibliographies, and indices without you counting passes.

```ts
await client.compile(latex, { engine: "latexmk" });
```

- ✅ Automatically handles multi-pass (BibTeX, cross-refs, TOC)
- ✅ Good for complex documents
- ❌ Slower (multiple passes)
- ❌ Less predictable timing

## Smart Compile — auto-detect

If you're unsure, use `compileSmart()`. It reads your `\usepackage` declarations and picks the right engine:

```ts
const result = await client.compileSmart(latex);
console.log(result.analysis?.engine); // "xelatex" — auto-detected
```

## Multi-Pass Compilation

For `pdflatex` and `xelatex`, set `runs` to control how many compiler passes are made:

```ts
// 3 passes: resolves BibTeX + cross-references
await client.compile(latex, { engine: "pdflatex", runs: 3 });
```

| Document type | Recommended runs |
|---------------|-----------------|
| Simple article (no cross-refs) | 1 (default) |
| With `\ref`, `\label` | 2 |
| With BibTeX / bibliography | 3 |
| With index (`makeindex`) | 3 |

## Plan Availability

Engine availability depends on your plan. Call `listEngines()` to check what's available on your key:

```ts
const engines = await client.listEngines();
// [{ name: "pdflatex", available: true }, { name: "lualatex", available: true }, ...]
```
